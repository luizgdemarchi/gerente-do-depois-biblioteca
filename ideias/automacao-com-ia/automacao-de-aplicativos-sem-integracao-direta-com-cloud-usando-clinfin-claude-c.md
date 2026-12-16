---
id: "f92a9e87-6a8a-4376-8626-35a348e6c663"
titulo: "Automação de aplicativos sem integração direta com Cloud usando CLINFIN/Claude Code"
categoria: "Automação com IA"
prioridade: "alta"
tipo: "ideia"
etiquetas: ["claudecode", "ia", "automacao", "opensource"]
versao: 1
atualizado_em: "2026-11-22T20:03:50.304213+00:00"
repositorio: "https://github.com/HKUDS/CLI-Anything"
---

# Automação de aplicativos sem integração direta com Cloud usando CLINFIN/Claude Code

Permitir que ferramentas de IA (como Claude) interajam com aplicativos de código aberto que não possuem integrações nativas, transformando o código-fonte em comandos executáveis.

## Como aplicar

1. Fornecer o código-fonte ou link do GitHub do aplicativo para o Claude Code
2. O Claude Code estuda o programa e cria comandos de automação
3. Executar tarefas pedindo comandos em linguagem natural (ex: 'corta os 3 primeiros segundos e exporta')

## Quando usar

- Quando o aplicativo alvo não possui integração com o Cloud (como mencionado no contexto de MCP)
- Para automatizar tarefas complexas em software de código aberto

## Cuidados

- Funciona primariamente com programas de código aberto
- Depende da capacidade de leitura e interpretação de código pelo Claude Code

## Repositório

[HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything) · 62637 estrelas

> Encontrado por busca pelo nome citado no vídeo; confira se é o projeto certo.

"CLI-Anything: Making ALL Software Agent-Native" -- CLI-Hub: https://clianything.cc/

CLI-Anything visa tornar qualquer software pronto para agentes de IA, transformando o código-fonte de aplicativos de código aberto em comandos executáveis através de um hub de CLIs. Isso permite que ferramentas de IA interajam com softwares que não têm integrações nativas com nuvens ou agentes.

### Como usar

1. Instale o hub CLI-Anything usando um gerenciador de pacotes Python.
2. Use o comando do hub para listar e instalar CLIs de aplicações específicas da comunidade.
3. Explore os demos para ver agentes de IA utilizando os CLIs gerados para produzir artefatos reais (ex: CAD, diagramas).

### Requisitos

- Python (versão 3.10 ou superior)
- Pip (gerenciador de pacotes Python)
- Ambiente de execução CLI

### Vale a pena?

Vale muito a pena guardar se você trabalha com automação avançada de IA ou precisa integrar modelos de linguagem (como Claude) a softwares legados ou de código aberto sem APIs oficiais. É uma ponte poderosa entre IA e o mundo real dos softwares.

## De onde veio

- [Vídeo original](https://www.instagram.com/reel/DflCah8DB5q/) · Fala · 0:00–0:04
  > o cloud acabou de matar mcp, se o aplicativo que você quer que o cloud use não tem integração
- [Vídeo original](https://www.instagram.com/reel/DflCah8DB5q/) · Fala · 0:04–0:09
  > agora dá pra criar essa integração de um outro jeito, isso é CLINFIN, ele faz o cloud
- [Vídeo original](https://www.instagram.com/reel/DflCah8DB5q/) · Fala · 0:17–0:21
  > cloud que quer e ele roda os comandos, você passa o código fonte do app ou o link
- [Vídeo original](https://www.instagram.com/reel/DflCah8DB5q/) · Legenda da publicação
  > O app que você usa não tem integração com o Claude? Agora dá pra resolver sem precisar de MCP.

O CLI-Anything é um projeto aberto da Universidade de Hong Kong. Você passa pro Claude Code o código-fonte do aplicativo ou o link do GitHub, ele estuda como o programa funciona e transforma tudo em comandos que ele mesmo usa.

Aí em vez de você caçar botão, é só pedir: “corta os 3 primeiros segundos e exporta”. Ele roda os comandos e entrega.

Já vem pronto pra Shotcut (vídeo), draw.io (diagramas) e LibreOffice (documentos), e os comandos ficam salvos pra você continuar pedindo sem montar nada de n…
