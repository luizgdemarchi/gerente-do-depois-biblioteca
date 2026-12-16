---
id: "452fb14d-d4b5-404b-89cd-c5dfc4720243"
titulo: "Execução em Máquinas Locais (Mac/Windows) com IA Instalada"
categoria: "Infraestrutura de IA"
prioridade: "baixa"
tipo: "ideia"
etiquetas: ["Local", "Desktop", "IA Instalada"]
versao: 1
atualizado_em: "2026-11-24T01:23:10.084121+00:00"
repositorio: "https://github.com/milind-soni/OpenMausBot"
---

# Execução em Máquinas Locais (Mac/Windows) com IA Instalada

Utilizar a IA como um agente instalado e logado diretamente no sistema operacional (Mac/Windows) para controle local e funcionalidade 'hands-on'.

## Como aplicar

1. Instalar a IA no ambiente local (Mac/Windows).
2. Garantir que o agente esteja logado no computador.
3. Verificar suporte de host control (macOS e Ubuntu Xorg).

## Quando usar

- Quando o acesso direto ao desktop do usuário é necessário para a automação (e.g., via VM isolada ou máquina própria).

## Cuidados

- Suporte limitado a Ubuntu Wayland atualmente.
- Requer instalação local do software.

## Repositório

[milind-soni/OpenMausBot](https://github.com/milind-soni/OpenMausBot) · 12076 estrelas

Open-source Grok Bot alternative with a virtual machine that bots can use

O OpenMausBot é uma alternativa de código aberto ao Grok Bot, que permite gerenciar múltiplos agentes de IA (como Claude e Codex) em um aplicativo de chat local, com a capacidade de cada agente ter sua própria personalidade, modelo e até um computador associado. Ele foca em ser local-first, mantendo dados e chaves no sistema do usuário, em vez de na nuvem.

### Como usar

1. Baixar o instalador apropriado para o sistema operacional (Mac, Windows ou Ubuntu).
2. Configurar as chaves de acesso dos provedores de IA nas configurações do aplicativo.
3. Adicionar e gerenciar os agentes como contatos em um aplicativo de chat.
4. Utilizar os recursos de agente com 'mãos', como controle de desktop ou execução de comandos com aprovação do usuário.

### Requisitos

- Sistema operacional (macOS, Windows, Ubuntu).
- CLIs de provedores de IA (ex: Claude, Codex) instalados localmente.
- Chaves de API ou credenciais dos provedores de IA.

### Vale a pena?

Serve para quem busca controle total e privacidade, rodando agentes de IA localmente em vez de depender de soluções de nuvem proprietárias. Vale a pena se a prioridade for soberania de dados e personalização extrema dos agentes.

## De onde veio

- [Vídeo original](https://www.instagram.com/reel/DfU1fLej-38/) · Fala · 0:17–0:19
  > Instala no Mac e Windows.
- [Vídeo original](https://www.instagram.com/reel/DfU1fLej-38/) · Fala · 0:21–0:23
  > Uma IA instalada e logada no computador.
- [Vídeo original](https://www.instagram.com/reel/DfU1fLej-38/) · Texto na imagem · 0:13
  > REPOSITÓRIO 434

e github.com/milind-soni/OpenMausBot

versioned build or wrapper) in Settings - Engines.

Local first. One small hamess server on 127.0.0.1 owns
every agent process. Transcripts, keys, and events live in

=/ .openmausbot , not a cloud.

Agents with hands. Each bot can use a cloud Linux desktop,
an isolated Local VM, or-—where the platform safety boundary
is currently certified—your own computer, plus 500+ apps
through Composio. Host control is available on macOS and
Ubuntu Xorg after explicit opt-in. Ubuntu Wayland host control
remains disabled while issue £345 is resolved.

T…
