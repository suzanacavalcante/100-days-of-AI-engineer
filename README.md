# 100 Days of AI Engineer

Desafio pessoal de 100 dias para estudar e praticar Engenharia de IA moderna, com cerca de 2 horas por dia: 1 hora de curso e 1 hora de prática.

## Sobre mim

Sou Data Engineer, formada em Engenharia de Software e pós-graduanda em Arquitetura de Software.

- **Dados:** Python (avançado), SQL, Databricks e Spark
- **Arquitetura:** desenvolvimento, manutenção, documentação e análise de trade-offs
- **Cloud e DevOps:** Docker, Kubernetes e Terraform
- **Certificações:** 3x Azure e 2x Databricks, estudando para AWS

## Objetivos

Quero trabalhar com Engenharia ou Arquitetura de IA, tanto no desenvolvimento quanto na manutenção de sistemas.

Ao final dos 100 dias, quero:

- Projetar sistemas de IA e justificar as decisões e os trade-offs
- Construir agentes com LangGraph, com guardrails, avaliação e observabilidade
- Ter um assistente de estudos com RAG e MCP em produção, como parte do meu portfólio

## Cursos

Todos de Aritra Basak, na Udemy:

1. [AI System Design for Engineers and Interviews](https://www.udemy.com/course/ai-system-design-for-engineers/)
2. [Harness & Loop Engineering: Multi-Agent AI with LangGraph](https://www.udemy.com/course/agentic-ai-engineering-loop-and-harness-engineering/)
3. [The Complete Full Stack AI Engineering Bootcamp](https://www.udemy.com/course/full-stack-ai-engineering-bootcamp/)

Este repositório guarda as minhas anotações e práticas, não o material dos cursos.

## Projeto contínuo

Um **assistente de estudos** que responde perguntas sobre as minhas próprias anotações e evolui a cada fase: do documento de design a um sistema com RAG, agentes, MCP, API e deploy.

## Progresso

| Fase | Tema | Dias | Entrega |
|---|---|---|---|
| 1 | AI System Design | 1–20 | Documento de design do assistente |
| 2 | Harness & Loop Engineering | 21–45 | Assistente multiagente com harness |
| 3 | Full Stack AI Engineering | 46–95 | Assistente com RAG, MCP e API |
| 4 | Fechamento | 96–100 | Deploy, demonstração e retrospectiva |

O plano é organizado por temas e pode mudar conforme o andamento dos cursos. Na fase 3, temas que já domino (Python, SQL e engenharia de dados) viram revisão rápida e dão lugar a AWS, avaliação, infraestrutura e segurança.

## Plano diário

### Fase 1: AI System Design

- [x] Dia 1: [Preparar o repositório e escrever os objetivos](dia-001/README.md)
- [x] Dia 2: [Fundamentos de system design: requisitos, latência, throughput, custo](dia-002/README.md)
- [ ] Dia 3: Escalabilidade, confiabilidade e estimativas de capacidade
- [ ] Dia 4: Componentes: API, banco, cache (Redis), filas
- [ ] Dia 5: Arquitetura orientada a eventos (Kafka) e um fluxo assíncrono
- [ ] Dia 6: Arquitetura de ML em produção: treino e inferência
- [ ] Dia 7: Caso: previsão de CTR do Google
- [ ] Dia 8: Caso: clusterização de usuários da HubSpot
- [ ] Dia 9: Caso: moderação de conteúdo do Facebook
- [ ] Dia 10: Revisão: refazer um caso em 45 minutos, como em entrevista
- [ ] Dia 11: Arquitetura de LLM e RAG: diagramar o pipeline
- [ ] Dia 12: Chunking e retrieval: comparar 3 estratégias
- [ ] Dia 13: Caso: estacionamento inteligente (SaaS)
- [ ] Dia 14: Caso: corretor gramatical com IA
- [ ] Dia 15: Caso: chatbot de entrevistas
- [ ] Dia 16: Arquitetura de agentes. Caso: deep research agent
- [ ] Dia 17: Caso: planejamento de eventos com multiagentes
- [ ] Dia 18: Caso: agente de viagens
- [ ] Dia 19: MLOps e LLMOps: versionamento, avaliação, monitoramento
- [ ] Dia 20: **Entrega:** documento de design do assistente de estudos

### Fase 2: Harness & Loop Engineering

- [ ] Dia 21: Loop de agente em Python puro
- [ ] Dia 22: Loop engineering: critérios de parada, retries, limite de passos
- [ ] Dia 23: Context engineering
- [ ] Dia 24: Harness engineering: tools, middleware, guardrails e validação
- [ ] Dia 25: LangGraph: estado, nós e arestas
- [ ] Dia 26: LangGraph: roteamento condicional
- [ ] Dia 27: LangGraph: loops com condição de saída
- [ ] Dia 28: LangGraph: tools e chamadas de função
- [ ] Dia 29: LangGraph: persistência, checkpoints e memória
- [ ] Dia 30: LangGraph: aprovação humana no fluxo
- [ ] Dia 31: LangGraph: streaming e tratamento de erros
- [ ] Dia 32: Padrão supervisor com vários agentes
- [ ] Dia 33: Subgrafos e passagem de tarefas entre agentes
- [ ] Dia 34: Revisão: agente do projeto com loop e tools
- [ ] Dia 35: Deep Agents: conceitos e primeiro agente
- [ ] Dia 36: Deep Agents: planejamento de tarefas
- [ ] Dia 37: Deep Agents: subagentes
- [ ] Dia 38: Deep Agents: arquivos e contexto
- [ ] Dia 39: Middleware: registrar e interceptar chamadas
- [ ] Dia 40: Guardrails de entrada e saída
- [ ] Dia 41: Validação de respostas com schemas
- [ ] Dia 42: Controles de execução: permissões, timeouts, orçamento de tokens
- [ ] Dia 43: Observabilidade: rastrear cada passo do agente
- [ ] Dia 44: Avaliação: 20 casos de teste para o agente
- [ ] Dia 45: **Entrega:** assistente multiagente com harness

### Fase 3: Full Stack AI Engineering

#### Fundamentos, AWS e avaliação

- [ ] Dia 46: Matemática para ML: vetores e matrizes
- [ ] Dia 47: Matemática para ML: derivadas e gradiente descendente
- [ ] Dia 48: Estatística descritiva e probabilidade
- [ ] Dia 49: Inferência estatística e testes de hipótese
- [ ] Dia 50: IA na AWS: Amazon Bedrock, modelos e APIs
- [ ] Dia 51: IA na AWS: RAG e agentes com Bedrock
- [ ] Dia 52: Visualização de dados
- [ ] Dia 53: Análise exploratória de um dataset público
- [ ] Dia 54: Feature engineering
- [ ] Dia 55: Avaliação de LLMs: datasets, métricas e juiz LLM
- [ ] Dia 56: Avaliação de agentes: trajetória, uso de tools e regressão

#### Machine learning

- [ ] Dia 57: Regressão linear e logística
- [ ] Dia 58: Árvores, random forest, boosting
- [ ] Dia 59: Métricas e validação cruzada
- [ ] Dia 60: Pipelines no Scikit-learn e ajuste de hiperparâmetros
- [ ] Dia 61: Clusterização
- [ ] Dia 62: Redução de dimensionalidade
- [ ] Dia 63: **Entrega:** projeto de ML do dado bruto ao modelo avaliado

#### Produção, infraestrutura e segurança

- [ ] Dia 64: FastAPI: servir o modelo
- [ ] Dia 65: Docker e Kubernetes: deploy da API
- [ ] Dia 66: Testes, logs e deploy da API
- [ ] Dia 67: Terraform: infraestrutura do assistente
- [ ] Dia 68: RAG no Databricks
- [ ] Dia 69: Segurança de aplicações com LLM: prompt injection e vazamento de dados
- [ ] Dia 70: Revisão: pipeline, modelo e API juntos

#### Deep learning e transformers

- [ ] Dia 71: Redes neurais e backpropagation
- [ ] Dia 72: PyTorch: tensores e autograd
- [ ] Dia 73: PyTorch: loop de treino
- [ ] Dia 74: PyTorch: regularização e avaliação
- [ ] Dia 75: Embeddings e tokenização
- [ ] Dia 76: Atenção: implementar self-attention
- [ ] Dia 77: Arquitetura transformer
- [ ] Dia 78: Hugging Face: modelos prontos
- [ ] Dia 79: **Entrega:** classificador de texto com transformer

#### LLMs, RAG e agentes

- [ ] Dia 80: LLM engineering: parâmetros, tokens, custo
- [ ] Dia 81: Prompting e saídas estruturadas
- [ ] Dia 82: LangChain: chains e prompts
- [ ] Dia 83: RAG básico sobre as anotações
- [ ] Dia 84: Bancos vetoriais
- [ ] Dia 85: Busca híbrida e reranking
- [ ] Dia 86: Reescrita de consultas
- [ ] Dia 87: Avaliação de RAG: fidelidade e relevância
- [ ] Dia 88: RAG no projeto, com citação das fontes
- [ ] Dia 89: Agentic RAG com LangGraph
- [ ] Dia 90: MCP: conceitos e uso de um servidor
- [ ] Dia 91: MCP: criar um servidor próprio
- [ ] Dia 92: Integrar o servidor MCP ao assistente
- [ ] Dia 93: Expor o assistente via FastAPI
- [ ] Dia 94: Docker Compose e cache
- [ ] Dia 95: Monitoramento de custo, latência e qualidade

### Fase 4: Fechamento

- [ ] Dia 96: Testes ponta a ponta e correção de falhas
- [ ] Dia 97: Deploy
- [ ] Dia 98: README, diagrama de arquitetura e vídeo de demonstração
- [ ] Dia 99: Simulado de entrevista de AI System Design
- [ ] Dia 100: Retrospectiva e publicação do desafio
