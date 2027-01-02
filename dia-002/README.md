# Dia 2: Fundamentos de system design

## Conceitos

### Requisitos

- **Funcionais:** o que o sistema faz.
- **Não funcionais:** como ele deve se comportar: latência, volume, disponibilidade, custo, qualidade e segurança.

### Latência

Medida em percentis (p50, p95, p99), porque a média esconde os casos lentos. Em LLMs há duas partes:

- **TTFT:** tempo até o primeiro token
- **Geração:** tokens de saída ÷ tokens por segundo

`latência total = TTFT + (tokens de saída / tokens por segundo)`

### Throughput e concorrência

- `RPS médio = requisições por dia / 86.400`
- `RPS de pico = RPS médio × fator de pico`
- `requisições simultâneas = RPS × latência` (Lei de Little)
- Em LLMs, o limite costuma ser em **tokens por minuto**, não só em requisições.

### Custo

`custo por requisição = (tokens de entrada × preço de entrada + tokens de saída × preço de saída) / 1.000.000`

## Exemplo resolvido

2.000 usuários por dia, 10 perguntas cada, pico de 5x, 3.000 tokens de entrada, 500 de saída, TTFT de 0,8 s e 50 tokens/s. Preços fictícios: US$ 3 (entrada) e US$ 15 (saída) por milhão de tokens.

| Métrica | Conta | Resultado |
|---|---|---|
| Requisições por dia | 2.000 × 10 | 20.000 |
| RPS de pico | 20.000 / 86.400 × 5 | ~1,16 |
| Latência total | 0,8 + 500 / 50 | 10,8 s |
| Simultâneas no pico | 1,16 × 10,8 | ~13 |
| Tokens de entrada por minuto no pico | 1,16 × 3.000 × 60 | ~208 mil |
| Custo por requisição | (3.000 × 3 + 500 × 15) / 1.000.000 | US$ 0,0165 |
| Custo por mês | 0,0165 × 20.000 × 30 | US$ 9.900 |

## Exercício

Um assistente interno responde dúvidas sobre a documentação de uma empresa:

- 50.000 usuários ativos por dia, 4 perguntas cada
- Pico de 3x
- 4.000 tokens de entrada e 300 de saída
- TTFT de 1 s e 60 tokens/s
- Preços fictícios: US$ 3 (entrada) e US$ 15 (saída) por milhão de tokens

### 1. Que perguntas você faria antes de desenhar o sistema?

**Resposta:**

- **Uso:** quem são as pessoas usuárias, em que horários usam e quanto o volume deve crescer?
- **Dados:** quais documentos, em que formato, qual o tamanho e com que frequência mudam?
- **Acesso:** todos podem ver todos os documentos ou há permissões por área?
- **Qualidade:** a resposta precisa citar a fonte? O que fazer quando não houver informação?
- **Latência:** há streaming? Qual a meta de p95 para o TTFT e para a resposta completa?
- **Disponibilidade:** o que acontece se o provedor do modelo cair?
- **Segurança:** há dados sensíveis? Eles podem sair da nuvem ou da região da empresa?
- **Custo:** qual o orçamento mensal?

### 2. Calcule o RPS de pico, a latência total e as requisições simultâneas

**Resposta:**

| Métrica | Conta | Resultado |
|---|---|---|
| Requisições por dia | 50.000 × 4 | 200.000 |
| RPS médio | 200.000 / 86.400 | ~2,31 |
| RPS de pico | 2,31 × 3 | ~6,94 |
| Latência total | 1 + 300 / 60 | 6 s |
| Simultâneas no pico | 6,94 × 6 | ~42 |

### 3. Calcule os tokens por minuto no pico e o custo mensal

**Resposta:**

| Métrica | Conta | Resultado |
|---|---|---|
| Tokens de entrada por minuto no pico | 6,94 × 4.000 × 60 | ~1,67 milhão |
| Tokens de saída por minuto no pico | 6,94 × 300 × 60 | 125 mil |
| Custo por requisição | (4.000 × 3 + 300 × 15) / 1.000.000 | US$ 0,0165 |
| Custo por dia | 0,0165 × 200.000 | US$ 3.300 |
| Custo por mês (30 dias) | 3.300 × 30 | US$ 99.000 |

### 4. Compare duas otimizações

- **A:** cache com 30% de acerto, sem chamada ao modelo nesses casos
- **B:** enviar 70% das perguntas para um modelo menor, a US$ 0,50 (entrada) e US$ 2,50 (saída)

Qual economiza mais? Quais são os riscos de cada uma?

**Resposta:**

| Cenário | Custo por mês | Economia |
|---|---|---|
| Sem otimização | US$ 99.000 | |
| A: cache | US$ 69.300 | US$ 29.700 (30%) |
| B: modelo menor | US$ 41.250 | US$ 57.750 (~58%) |
| A + B | US$ 28.875 | US$ 70.125 (~71%) |

- **B:** 70% × 0,00275 + 30% × 0,0165 = US$ 0,006875 por requisição.
- **A + B** supõe que o acerto do cache se distribui igualmente entre perguntas simples e complexas.
- As contas não incluem o custo de manter o cache nem o de classificar as perguntas.

**B economiza mais.**

| Otimização | Riscos | Como reduzir |
|---|---|---|
| A: cache | Resposta desatualizada quando o documento muda; resposta errada para pergunta apenas parecida (cache semântico); vazamento entre pessoas com permissões diferentes | Invalidar ao atualizar documentos, limiar de similaridade alto, chave com as permissões |
| B: modelo menor | Queda de qualidade; pergunta difícil enviada ao modelo errado; dois modelos para avaliar e manter | Conjunto de avaliação antes de trocar, escalar para o modelo maior em caso de dúvida, monitorar por modelo |

**Decisão:** começaria pelo B, validado com um conjunto de avaliação, e adicionaria o cache depois de medir quantas perguntas realmente se repetem, porque os 30% são uma suposição.
