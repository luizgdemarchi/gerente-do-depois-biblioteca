---
id: "07da44d0-e85e-4c77-ae11-1da71b2205f1"
titulo: "Conjunto de skills de game dev com roteador para agentes de código (Godot, Unity, Unreal e mais)"
categoria: "Produtividade com IA aplicada a desenvolvimento de jogos"
prioridade: "media"
tipo: "ideia"
etiquetas: ["gamedev", "agent-skills", "claude-code", "cursor", "codex", "godot", "unity", "unreal", "prototipagem", "prompts"]
versao: 1
atualizado_em: "2026-12-25T00:57:23.458383+00:00"
repositorio: "https://github.com/gamedev-skills/awesome-gamedev-agent-skills"
---

# Conjunto de skills de game dev com roteador para agentes de código (Godot, Unity, Unreal e mais)

Dar a agentes de código (Claude Code, Codex, Cursor, Copilot, Gemini CLI etc.) um pacote pronto de 82 habilidades especializadas em desenvolvimento de jogos, cobrindo 12 engines — Godot, Unity, Unreal, Bevy, Phaser, three.js, Roblox e outras — além de um 'router' que escolhe qual skill aplicar conforme a tarefa. Na prática, serve para obter orientação específica de engine, padrões de código, física, animação, UI, áudio e empacotamento sem precisar pedir tudo manualmente nem escrever prompts genéricos. Inclui o fluxo 'Game Loop', pensado para transformar uma ideia vaga em um jogo jogável e depois refiná-lo com ciclos de playtest, mantendo engine e versão quando o projeto já existe. A utilidade está em reduzir o custo de/contexto perdido em projetos de jogo, que costumam exigir conhecimento disperso entre engine, linguagem e boas práticas específicas.

## Como aplicar

1. Defina antes em qual engine (e versão) o projeto será feito; o pacote só ajuda se houver um alvo concreto
2. Crie ou abra a pasta do projeto onde o agente será usado
3. Use o instalador de skills do ecossistema Node/npm para adicionar este repositório de skills ao projeto, aceitando o prompt automático
4. No arquivo de instruções que seu agente lê (AGENTS.md, ou CLAUDE.md/GEMINI.md conforme a ferramenta), acrescente uma linha indicando que toda tarefa de desenvolvimento de jogo deve carregar primeiro a skill de roteamento e seguir o que ela apontar
5. Abra a pasta no agente e inicie uma nova conversa para que o carregamento das instruções aconteça
6. Descreva a tarefa em linguagem natural (ex.: 'quero um pulo com coyote time e variável de altura'); não é preciso nomear a skill
7. Se o agente não acionar o roteamento sozinho, chame a skill de roteamento explicitamente pelo atalho do agente, ou a do Game Loop quando a intenção for criar um jogo do zero
8. Revise o resultado, jogue o build gerado e devolva ao agente as sensações que faltam (feedback de playtest) para refinar
9. Com o tempo, fixe no arquivo de instruções do projeto as escolhas que se repetem (controles, escala, estilo de arte) para reduzir retrabalho
10. Se alguma skill estiver desatualizada para sua versão de engine, trate como contribuição upstream ou contorne com instruções locais

## Quando usar

- Ao iniciar um protótipo ou game jam em Godot, Unity, Unreal, Bevy, Phaser, three.js ou Roblox com ajuda de agente de IA
- Quando o agente entrega código genérico e ignora as convenções/idiomatismo da engine escolhida
- Para transformar uma ideia abstrata ('um jogo de corrida de descida') em um jogo jogável e iterar via playtests
- Ao trabalhar em projeto existente que precisa manter engine e versão já definidas
- Quando se quer padronizar o comportamento do agente em um time com um arquivo de instruções do projeto
- Para consultar padrões pontuais (pulo, colisão, animação, UI, áudio, empacotamento) em vez de pesquisar em várias fontes
- Como referência de catálogo de skills quando você escreve suas próprias skills para outros domínios

## Cuidados

- Repositório é conteúdo de terceiros: as skills injetam instruções no seu agente, então revise antes de confiar e rode em ambiente controlado
- A qualidade final do jogo depende do modelo, do agente e do seu preparo em game design; o pacote orienta, não substitui criterio
- Cobertura por engine é desigual e pode defasar em relação a versões muito novas (o próprio projeto publica uma tabela de engines verificadas)
- Só há benefício real com agentes compatíveis com o formato Agent Skills; em ferramentas sem suporte, o acervo vira apenas documentação
- A instalação usa Node/npm e acessa rede; em projetos corporativos pode exigir aprovação de segurança e travamento de versão
- Licença Apache-2.0, mas ativos gerados (assets, personagens, áudio) podem precisar de licenciamento próprio
- Readme traz seções patrocinadas; isso não altera o roteamento segundo o autor, mas exige atenção ao avaliar links

## Repositório

[gamedev-skills/awesome-gamedev-agent-skills](https://github.com/gamedev-skills/awesome-gamedev-agent-skills) · 17621 estrelas

Game dev agent skills for Claude Code, Codex, Cursor and more. 82 game development skills for Godot, Unity, Unreal, Bevy, Phaser, three.js, Roblox and 5 more engines, with a router that picks what your project needs. Game Loop turns a rough idea into a playable game and refines it through playtests.

Repositório open source (Apache-2.0) que reúne 82 skills de desenvolvimento de jogos para agentes de código, distribuídas por 12 engines — Godot, Unity, Unreal, Bevy, Phaser, three.js, Roblox e outras — mais um 'router' que seleciona a skill adequada conforme a tarefa pedida. Instala-se na pasta do projeto e ativa-se com uma linha no arquivo de instruções que o agente lê, sem precisar nomear skills no prompt. Traz ainda o Game Loop, voltado a partir de uma ideia vaga gerar um jogo jogável e refiná-lo com playtests, preservando engine e versão em projetos existentes.

### Como usar

1. Instale o acervo de skills na pasta do projeto com o instalador de skills via Node/npm
2. Adicione ao arquivo de instruções do agente uma linha mandando carregar a skill de roteamento antes de qualquer tarefa de game dev
3. Abra a pasta no agente e inicie uma nova conversa para o carregamento valer
4. Descreva a intenção em linguagem natural e deixe o roteador escolher a skill
5. Se não acionar sozinho, invoque o roteamento (ou o Game Loop) pelo comando do agente
6. Teste o build, rode playtests e peça ajustes focados na sensação do jogo
7. Consulte o catálogo publicado no site para ver o que existe antes de pedir algo novo
8. Congerre acordos recorrentes no arquivo de instruções do projeto para diminuir retrabalho

### Requisitos

- Um agente compatível com o formato Agent Skills (Claude Code, Codex, Cursor, Copilot, Gemini CLI ou similar)
- Node/npm disponível para rodar o instalador de skills e acesso à rede
- Pasta de projeto onde as skills serão instaladas
- Engine e SDK da engine-alvo instalados para compilar e testar o que for gerado
- Conhecimento mínimo de game design para avaliar e direcionar os resultados
- Licença Apache-2.0 aceita e política interna que permita instruções de terceiros no fluxo de IA

### Vale a pena?

Serve como camada de conhecimento padronizada para acelerar protótipos e reduzir código genérico em projetos de jogo com agentes de IA. Vale guardar se você prototipa em Godot, Unity, Unreal, Bevy, Phaser, three.js ou Roblox, ou se quer um modelo de roteamento de skills para copiar em outros domínios. Revise as skills antes de confiar (são instruções de terceiros), confirme a compatibilidade com sua versão de engine e não espere que o pacote substitua criterio de design.

## De onde veio

- [Repositório](https://github.com/gamedev-skills/awesome-gamedev-agent-skills) · README do repositório
  > Game dev agent skills for Claude Code, Codex, Cursor and more. 82 game development skills for Godot, Unity, Unreal, Bevy, Phaser, three.js, Roblox and 5 more engines, with a router that picks what your project needs. Game Loop turns a rough idea into a playable game and refines it through playtests.
