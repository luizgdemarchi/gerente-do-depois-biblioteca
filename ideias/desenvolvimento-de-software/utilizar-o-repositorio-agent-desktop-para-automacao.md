---
id: "a1e71698-bb0b-4be2-93c1-fdac562c1cd9"
titulo: "Utilizar o repositório Agent Desktop para automação"
categoria: "Desenvolvimento de Software"
prioridade: "media"
tipo: "ideia"
etiquetas: ["automação", "desktop", "vercel-labs"]
versao: 1
atualizado_em: "2026-11-09T06:00:51.440840+00:00"
repositorio: "https://github.com/vercel-labs/agent-desktop"
---

# Utilizar o repositório Agent Desktop para automação

Acessar e utilizar o repositório Agent Desktop, que é disponibilizado gratuitamente, para fins de automação ou desenvolvimento.

## Como aplicar

1. Acessar o link GITHUB.COM/VERCEL-LABS/AGENT-DESKTOP.
2. Explorar a documentação do repositório.
3. Implementar as funcionalidades desejadas.

## Quando usar

- Quando precisar de uma ferramenta de desktop para tarefas automatizadas.

## Cuidados

- Requer familiaridade com repositórios Git e o ambiente de desenvolvimento.

## Repositório

[vercel-labs/agent-desktop](https://github.com/vercel-labs/agent-desktop) · 19756 estrelas

Computer use CLI for AI agents

O agent-desktop permite que agentes de IA interajam e operem aplicativos de desktop (macOS, Windows e Linux) lendo a árvore de acessibilidade em formato JSON, sem depender de capturas de tela ou correspondência de pixels. O agente usa os referenciadores (refs) retornados para clicar ou digitar, verificando o resultado a cada passo.

### Como usar

1. Instale o pacote globalmente via npm, ou use gerenciadores como Homebrew (macOS/Linux).
2. Execute comandos como `agent-desktop snapshot --app [nome_app] -i` para obter uma descrição interativa dos elementos do aplicativo.
3. Use comandos como `agent-desktop click @referencia` para realizar ações em um elemento específico capturado.
4. Observe o estado novamente com `agent-desktop snapshot` para verificar se a ação foi bem-sucedida.
5. Para integração com agentes, instale o skill correspondente usando `npx skills add`.

### Requisitos

- Sistema operacional compatível (macOS, Windows, Linux).
- Node.js e npm (ou Bun, Yarn, pnpm) para instalação via npm.
- Permissões de Acessibilidade concedidas no sistema operacional (especialmente no macOS).

### Vale a pena?

É muito útil para quem está construindo agentes de IA que precisam automatizar fluxos complexos em aplicativos de desktop reais, pois evita a fragilidade das abordagens baseadas em imagem. Vale a pena guardar se o foco for automação robusta em ambientes de desktop.

## De onde veio

- [Vídeo original](https://www.instagram.com/reel/DffJIkfjDOX/) · Texto na imagem · 0:21
  > O repositório

* GITHUB.COM/VERCEL-LABS/AGENT-DESKTOP

O repositório é
- [Vídeo original](https://www.instagram.com/reel/DffJIkfjDOX/) · Texto na imagem · 0:22
  > O repositório

GITHUB.COM/VERCEL-LABS/AGENT-DESKTOP

grátis,
