---
id: "a104cc80-dee0-4ece-8660-4b23ac7e8488"
titulo: "LLM Wiki: wiki persistente em markdown mantida por LLM em vez de RAG"
categoria: "IA / base de conhecimento"
prioridade: "media"
tipo: "ideia"
etiquetas: ["LLM", "wiki", "bases-de-conhecimento", "RAG", "markdown"]
versao: 1
atualizado_em: "2026-12-29T00:17:41.391868+00:00"
repositorio: "https://github.com/nashsu/llm_wiki"
---

# LLM Wiki: wiki persistente em markdown mantida por LLM em vez de RAG

Construir uma base de conhecimento pessoal onde o LLM não apenas recupera fragmentos de documentos na hora da consulta, mas incrementalmente cria e mantém um wiki persistente, estruturado e interligado em arquivos markdown que fica entre o usuário e as fontes brutas.

## Como aplicar

1. Adicionar uma nova fonte ao sistema
2. Deixar o LLM não apenas indexar/recuperar a fonte, mas atualizar a wiki persistente com decisões estruturadas
3. Manter os arquivos markdown interligados entre si
4. Consulta posterior partir da wiki mantida, não da justaposição de fragmentos brutos

## Quando usar

- Ao organizar uma base de conhecimento pessoal ou de projeto a partir de múltiplas fontes
- Quando sistemas de recuperação por fragmentos (NotebookLM, upload em ChatGPT, RAG comum) se mostram insuficientes porque nada é acumulado

## Cuidados

- Trechos OCR estão truncados e parciais; muitos detalhes do padrão não foram lidos
- Depende de um agente LLM (ex.: OpenAI Codex, Claude Code, Ollama) disponível para executar a manutenção

## Repositório

[nashsu/llm_wiki](https://github.com/nashsu/llm_wiki) · 22478 estrelas

> Encontrado por busca pelo nome citado no vídeo; confira se é o projeto certo.

LLM Wiki is a cross-platform desktop application that turns your documents into an organized, interlinked knowledge base — automatically. Instead of traditional RAG (retrieve-and-answer from scratch every time), the LLM incrementally builds and maintains a persistent wiki from your sources。

LLM Wiki é uma aplicação desktop que cria e mantém uma wiki persistente em markdown usando LLMs. Ao invés de recuperar fragmentos de documentos a cada consulta (como RAG tradicional), ele constrói uma base de conhecimento incrementalmente, mantendo-a atualizada e estruturada com links entre páginas.

### Como usar

1. Instale a aplicação desktop em seu sistema operacional.
2. Importe documentos em diversos formatos (PDF, DOCX, EPUB, imagens, URLs etc) através da interface ou arrastando arquivos.
3. O LLM analisa os documentos automaticamente e gera páginas de wiki em markdown com links internos.
4. Utilize a interface de chat para fazer perguntas e navegar pela wiki criada.
5. A wiki é mantida atualizada automaticamente quando novos documentos são adicionados.
6. Exporte projetos para migração entre dispositivos quando necessário.

### Requisitos

- Sistema operacional Windows, macOS ou Linux.
- Conexão com internet para chamadas a APIs de LLM.
- Modelos de linguagem compatíveis (configuráveis por projeto).
- Para funcionalidades avançadas: API keys de serviços como OpenAI, Tavily ou SerpApi.

### Vale a pena?

Serve para criar uma base de conhecimento pessoal que evolui automaticamente com seu uso. Vale a pena guardar se você trabalha com grande quantidade de documentos e precisa de uma solução que mantenha a organização sem esforço manual. A abordagem incremental evita recálculos custosos e permite histórico de mudanças.

## De onde veio

- [Vídeo original](https://www.instagram.com/reel/Dgvvi5Txj8U/) · Texto na imagem · 1:01
  > N-WIKI

Ulm-wiki.md I

é LLM Wiki

A pattern for building personal knowledge
bases using LLMSs.

This is an idea file, it is designed to be copy
pasted to your own LLM Agentde.g. OpenAl
Codex, Claude Code, Opa à oretc.).
lts goal is to communicall
but your agent will build |
collaboration with you.

é The core idea

collection d
chunks at q
- [Vídeo original](https://www.instagram.com/reel/Dgvvi5Txj8U/) · Texto na imagem · 1:03
  > Tive documents, ana the LLM has to tina ana
piece together the relevant fragments every
time. Nothing is built up. NotebookLM,
ChatGPT file uploads, and most RAG systems
work this way.

The idea here is different. Instead of just
retrieving from raw documents at query time,
the LLM incrementally builds and maintains
a persistent wiki — a structured, interlinked
collection of markdown files that sits between
you and the raw sources. When you add a
new source, the LLM doesn't just index it for
later retrieval. It reads it, ex
information, and integraté
wiki — updating entity pa
summaries, noting…
