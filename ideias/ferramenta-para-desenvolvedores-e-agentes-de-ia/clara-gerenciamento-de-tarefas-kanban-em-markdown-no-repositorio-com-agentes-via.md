---
id: "3b92e4b4-9bfd-498f-a6ae-227ede26b6a7"
titulo: "Clara: gerenciamento de tarefas Kanban em Markdown no repositório com agentes via MCP"
categoria: "Ferramenta para desenvolvedores e agentes de IA"
prioridade: "alta"
tipo: "ideia"
etiquetas: ["Clara", "Kanban", "Markdown", "MCP", "Agentes de código", "Open source", "GitHub"]
versao: 1
atualizado_em: "2026-12-16T18:18:23.485990+00:00"
repositorio: "https://github.com/sherwinvishesh/clara"
---

# Clara: gerenciamento de tarefas Kanban em Markdown no repositório com agentes via MCP

Permitir que agentes de código puxem tarefas de um quadro Kanban interno em arquivos Markdown, criem branches e preparem o código para revisão, sem depender de servidor externo.

## Como aplicar

1. Adicionar o projeto Clara ao repositório
2. Criar as tarefas em arquivos Markdown no quadro interno
3. Conectar o agente de código aos cards por MCP
4. Deixar o agente puxar o card, criar a branch e programar
5. Revisar o código preparado pelo agente

## Quando usar

- Gerenciar tarefas dentro do repositório sem ferramenta externa de Kanban
- Integrar agentes de IA a cards de tarefa via MCP
- Automatizar criação de branch e implementação a partir de cards

## Cuidados

- Exige que o agente de código suporte MCP
- Depende da adoção do projeto Clara no repositório
- O material não detalha requisitos específicos de instalação

## Repositório

[sherwinvishesh/clara](https://github.com/sherwinvishesh/clara) · 1051 estrelas

> Encontrado por busca pelo nome citado no vídeo; confira se é o projeto certo.

Project management for software teams that work with coding agents. The board is Markdown in your repo; people use a CLI and a web board, agents use MCP.

Clara é um sistema de gerenciamento de projetos para equipes que trabalham com agentes de código. O quadro Kanban fica dentro do repositório como uma pasta de arquivos Markdown (.clara/), sem servidor, banco de dados ou conta externa. Agentes usam o mesmo quadro via MCP, com 19 ferramentas para encontrar, reclamar, ler e entregar tickets, trabalhando em branches e worktrees próprios do git. O trabalho fica pronto para revisão humana e ninguém move seu próprio ticket para feito sem aprovação. Inclui ainda um segundo cérebro vinculado a tickets, documentos e código, e permite importar de Jira, Linear, GitHub Issues, Trello e outros.

### Como usar

1. Instale o pacote clara-ipm como dependência de desenvolvimento em um projeto com Node 22 ou superior.
2. Inicialize o Clara no repositório para criar a pasta de quadros e fazer a configuração inicial.
3. Adicione tickets ao quadro Kanban com título e pontos, se desejar.
4. Abra o quadro web localmente para visualizar o board, o cérebro e as sprints.
5. Configure seu agente de código com o comando de setup para usar o Clara via MCP.
6. Deixe o agente reclamar um ticket pronto, trabalhar em uma worktree própria e entregar para revisão.
7. Revise o trabalho entregue, aprove para mesclar na branch principal ou solicite alterações.

### Requisitos

- Node.js versão 22 ou superior
- npm ou npx
- Repositório Git
- Linha de comando para executar o Clara localmente
- Agente de código compatível com MCP (opcional, para automação)

### Vale a pena?

Serve para equipes que querem organizar o trabalho de agentes de IA sem depender de serviços externos como Jira ou Linear, mantendo tudo versionado em Markdown dentro do repositório. Vale a pena guardar porque combina quadros Kanban locais, integração direta com agentes via MCP, worktrees isolados e memória persistente do projeto, reduzindo retrabalho e mantendo guardrails com aprovação humana. É especialmente útil para times que já usam agentes de código e precisam de rastreabilidade sem infraestrutura adicional.

## De onde veio

- [Vídeo original](https://www.instagram.com/reel/Dg-TZnLhAd1/) · Fala · 0:00–0:04
  > Seu agente de código agora pode pegar tarefas do seu Kanban sozinho.
- [Vídeo original](https://www.instagram.com/reel/Dg-TZnLhAd1/) · Fala · 0:04–0:09
  > Esse projeto cria um quadro de tarefas dentro do seu repositorio usando arquivos markdown,
- [Vídeo original](https://www.instagram.com/reel/Dg-TZnLhAd1/) · Fala · 0:09–0:11
  > sem precisar de servidor.
- [Vídeo original](https://www.instagram.com/reel/Dg-TZnLhAd1/) · Fala · 0:11–0:16
  > Você abre as tarefas pelo terminal e os agentes de IA puxam o card sozinhos por MCP,
- [Vídeo original](https://www.instagram.com/reel/Dg-TZnLhAd1/) · Fala · 0:16–0:18
  > criam a branch e programam.
- [Vídeo original](https://www.instagram.com/reel/Dg-TZnLhAd1/) · Fala · 0:18–0:21
  > No final, ele estimando o código para revisar.
- [Vídeo original](https://www.instagram.com/reel/Dg-TZnLhAd1/) · Legenda da publicação
  > O Clara coloca o gerenciamento de tarefas dentro do seu repositório em arquivos Markdown. Os agentes de código pegam os cards sozinhos via MCP, criam branches e deixam tudo pronto pra você revisar. Comenta KANBAN que eu te mando o link no direct.

#ia #programacao #aiagents #claudecode #github #opensource #devtools
