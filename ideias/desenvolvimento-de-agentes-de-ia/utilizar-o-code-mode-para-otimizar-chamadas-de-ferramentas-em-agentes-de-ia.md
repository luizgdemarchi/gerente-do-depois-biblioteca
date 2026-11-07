---
id: "7bdfd924-600f-4d05-bdc8-e627e87ac9b1"
titulo: "Utilizar o Code Mode para otimizar chamadas de ferramentas em agentes de IA"
categoria: "Desenvolvimento de Agentes de IA"
prioridade: "alta"
tipo: "ideia"
etiquetas: ["Claude", "CodeMode", "Cloudflare", "Otimização de Tokens"]
versao: 1
atualizado_em: "2026-11-07T17:18:45.089788+00:00"
repositorio: "https://github.com/universal-tool-calling-protocol/code-mode"
---

# Utilizar o Code Mode para otimizar chamadas de ferramentas em agentes de IA

Reduzir drasticamente o custo em tokens em tarefas complexas, substituindo múltiplas chamadas sequenciais por um código executado em sandbox.

## Como aplicar

1. Converter ferramentas em uma API em TypeScript
2. Permitir que o modelo gere um código que chame todas as ferramentas de uma vez
3. Executar o código em uma sandbox

## Quando usar

- Tarefas grandes que exigem dezenas de interações de ferramentas
- Quando o custo de tokens por chamada de ferramenta é alto

## Cuidados

- Requer integração com a API da Cloudflare
- Depende da capacidade do modelo de gerar código funcional

## Repositório

[universal-tool-calling-protocol/code-mode](https://github.com/universal-tool-calling-protocol/code-mode) · 1647 estrelas

> Encontrado por busca pelo nome citado no vídeo; confira se é o projeto certo.

🔌 Plug-and-play library to enable agents to call MCP and UTCP tools via code execution. 

O Code-Mode é uma biblioteca que permite transformar agentes de IA de simples chamadores de ferramentas em executores de código. Em vez de fazer múltiplas chamadas de API sequenciais, o agente executa um código (TypeScript) em um sandbox, permitindo que ele orquestre fluxos de trabalho complexos em uma única requisição, otimizando custos e ganhando velocidade.

### Como usar

1. Instalar a biblioteca via npm.
2. Inicializar o cliente CodeMode.
3. Registrar as ferramentas necessárias usando a configuração MCP.
4. Executar a cadeia de ferramentas desejada através de uma chamada de código única.
5. Para agentes com acesso a shell, usar o CLI `utcp` é recomendado para configuração autônoma e execução de fluxos de trabalho.

### Requisitos

- Node.js/npm
- Ambiente de execução compatível (TypeScript/JavaScript)
- Configuração de ferramentas via Protocolo Universal (MCP, HTTP, File, CLI)

### Vale a pena?

É altamente vantajoso para ambientes que utilizam agentes de IA em tarefas complexas, pois gera economias significativas de custo em tokens (comparado a chamadas sequenciais) e melhora a eficiência. Recomenda-se guardar para quem busca otimizar custos e performance em agentes avançados.

## De onde veio

- [Vídeo original](https://www.instagram.com/reel/DfRufBAj8y8/) · Fala · 0:06–0:10
  > Hoje o agente chama uma ferramenta e a resposta volta pro modelo.
- [Vídeo original](https://www.instagram.com/reel/DfRufBAj8y8/) · Fala · 0:10–0:11
  > Chama outra e volta de novo.
- [Vídeo original](https://www.instagram.com/reel/DfRufBAj8y8/) · Fala · 0:11–0:15
  > Numa tarefa grande, são dezenas de voltas e cada uma gasta Tolkien.
- [Vídeo original](https://www.instagram.com/reel/DfRufBAj8y8/) · Fala · 0:16–0:20
  > As ferramentas viram uma API em TypeScript e o Cloud escreve um código
- [Vídeo original](https://www.instagram.com/reel/DfRufBAj8y8/) · Fala · 0:20–0:22
  > que resolve tudo de uma vez numa sandbox.
- [Vídeo original](https://www.instagram.com/reel/DfRufBAj8y8/) · Fala · 0:25–0:27
  > e quase nenhuma chamada de ferramenta.
- [Vídeo original](https://www.instagram.com/reel/DfRufBAj8y8/) · Fala · 0:27–0:32
  > Na API da Cloudflare virou duas ferramentas e mil tokens no lugar de um milhão.
