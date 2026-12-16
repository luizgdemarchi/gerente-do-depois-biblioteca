---
id: "1ca330ef-2005-41b7-8f88-aea3d08ca004"
titulo: "Fluxo de Design e Revisão de Software com Agentes de IA (Elephant-Goldfish)"
categoria: "Desenvolvimento de Software com IA"
prioridade: "media"
tipo: "ideia"
etiquetas: ["ai-agents", "spec-driven-development", "multi-agent", "prompt-engineering"]
versao: 1
atualizado_em: "2026-11-09T07:25:42.336467+00:00"
repositorio: "https://github.com/google/elephant-goldfish-model"
---

# Fluxo de Design e Revisão de Software com Agentes de IA (Elephant-Goldfish)

Auxiliar no desenvolvimento de especificações de software, guiando desde a ideação inicial (Elephant) até a revisão crítica de suposições e pontos cegos (Goldfish), garantindo especificações mais robustas antes da implementação.

## Como aplicar

1. Usar o agente para debater a ideia e obter um breve de conceitos.
2. Transformar o breve em um rascunho de especificação detalhado.
3. Submeter o rascunho a revisores de IA (Goldfish) para encontrar falhas.
4. Resolver os pontos levantados pelos revisores em conjunto com a IA.
5. Aprovar a especificação finalizada e prosseguir com a codificação.

## Quando usar

- Ao iniciar o design de uma nova funcionalidade ou arquitetura.
- Quando há incerteza sobre requisitos, trade-offs ou suposições não declaradas.
- Antes de escrever o código de implementação final.

## Cuidados

- Não substitui testes automatizados nem julgamento humano.
- Requer agentes de IA compatíveis (ex: Claude Code, Antigravity).
- A qualidade depende da clareza dos insumos iniciais.

## Repositório

[google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model) · 15416 estrelas

Open-source plugin for designing and reviewing software with agents

Elephant-Goldfish Model é um plugin para assistentes de codificação que implementa um fluxo de design e revisão de software. O 'Elephant' ajuda a conceber a ideia, e o 'Goldfish' revisa o rascunho sem o contexto da conversa inicial, expondo suposições ocultas. O usuário aprova o design antes da implementação.

### Como usar

1. Instalar o plugin no agente de IA desejado (ex: Claude Code ou Antigravity).
2. Iniciar um tópico de design com o comando de brainstorming.
3. Gerar o rascunho da especificação.
4. Executar a revisão com o comando de revisão sobre o rascunho gerado.
5. Aprovar o design após as correções.

### Requisitos

- Acesso a um agente de IA compatível (Claude Code, Antigravity, etc.).
- Instalação do plugin Elephant-Goldfish-Model no agente.
- Projeto de software com requisitos a serem definidos.

### Vale a pena?

Vale a pena guardar para equipes que utilizam LLMs no ciclo de desenvolvimento, pois força uma disciplina de design que muitas vezes é pulada na pressa por entregar código.

## De onde veio

- [Repositório](https://github.com/google/elephant-goldfish-model) · README do repositório
  > Open-source plugin for designing and reviewing software with agents
