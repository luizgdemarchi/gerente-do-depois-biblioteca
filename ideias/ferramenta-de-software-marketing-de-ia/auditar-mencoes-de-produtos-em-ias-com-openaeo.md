---
id: "0bacc8e4-a682-4819-83bf-b7ebe1eb63dc"
titulo: "Auditar menções de produtos em IAs com OpenAEO"
categoria: "Ferramenta de software / Marketing de IA"
prioridade: "alta"
tipo: "ideia"
etiquetas: ["OpenAEO", "IA", "auditoria", "SaaS", "marketing"]
versao: 1
atualizado_em: "2026-12-22T12:48:32.448140+00:00"
repositorio: "https://github.com/wespreadjam/openaeo"
---

# Auditar menções de produtos em IAs com OpenAEO

Rodar auditoria automatizada para verificar se modelos de IA como ChatGPT e Perplexity recomendam o produto do usuário, detectar erros de preço ou indicação de concorrentes e gerar um plano ranqueado de ajustes no site para aparecer nas respostas.

## Como aplicar

1. Acessar o repositório OpenAEO (link enviado por direct)
2. Rodar a auditoria simulando dúvidas reais de compra
3. Verificar se as IAs erraram preços, recursos ou indicaram concorrentes
4. Aplicar os ajustes recomendados no site com base no plano gerado

## Quando usar

- Quando vender software ou SaaS
- Para monitorar como IAs enxergam a marca
- Antes de divulgar o produto em canais de IA

## Cuidados

- Requer contato para obter o link da auditoria
- Voltado para quem vende software
- Depende da disponibilidade da ferramenta de código aberto

## Repositório

[wespreadjam/openaeo](https://github.com/wespreadjam/openaeo) · 1856 estrelas

> Encontrado por busca pelo nome citado no vídeo; confira se é o projeto certo.

OpenAEO é um projeto open-source de AEO (Answer Engine Optimization) que ajuda a auditar se produtos são recomendados por IAs como ChatGPT, Claude, Gemini, Perplexity, Copilot e Google AI. Ele gera perguntas de compradores, consulta as IAs, pontua menções e citações, verifica precisão de preços e recursos, identifica concorrentes favorecidos, inspeciona o site para crawlers de IA e produz um plano de correções ranqueado para melhorar a presença do produto nas respostas das IAs.

### Como usar

1. Instale a skill do OpenAEO no Claude Code ou clone o repositório e aponte seu agente de codificação para o arquivo SKILL.md.
2. Solicite uma auditoria do seu site, por exemplo pedindo para rodar um OpenAEO audit no endereço desejado.
3. O agente constrói perguntas de compradores por persona, orçamento, país, uso, comparações e preços.
4. As perguntas são enviadas para as IAs e as respostas são coletadas para análise.
5. O sistema pontua menções, citações e recomendações reais do seu produto e dos concorrentes.
6. São verificados preços, planos e recursos contra seu site ao vivo, identificando erros e confusões com outras empresas.
7. O site é inspecionado quanto a crawlers de IA, robots.txt, JavaScript, schema, sitemaps e llms.txt.
8. É gerada uma lista ranqueada de correções com evidências, incluindo páginas de perguntas do comprador, e-mails de correção e atualizações de documentação.
9. Opcionalmente, o agente edita o código do site em um branch se você autorizar.
10. Configure rastreamento de indicações de IA, como GA4 ou PostHog, e atribua cadastros para medir resultados.
11. Reexecute a auditoria após aplicar as correções para comparar o que mudou.

### Requisitos

- Um agente de coding compatível, como Claude Code, ou acesso ao repositório clonado.
- Python 3 para os scripts auxiliares.
- Acesso ao site cujo produto será auditado.
- Possibilidade de editar o código do site ou criar um branch para aplicar correções.
- Conta em ferramentas de análise, como GA4 ou PostHog, se quiser rastrear indicações de IA.

### Vale a pena?

Serve na prática para empresas que querem entender como as IAs respondem sobre seu produto, corrigir informações erradas de preço ou recursos e aparecer mais em recomendações de compra. Vale a pena guardar porque oferece um método gratuito e aberto de auditoria de AEO, com plano de ações priorizado e rastreamento ao longo do tempo, sem depender de APIs pagas ou dashboards fechados.

## De onde veio

- [Vídeo original](https://www.instagram.com/reel/DhPrxZDgPIV/) · Fala · 0:00–0:04
  > Descubra o que o chat GPT e o Cloud falam do seu produto.
- [Vídeo original](https://www.instagram.com/reel/DhPrxZDgPIV/) · Fala · 0:04–0:09
  > Esse repositório roda uma auditoria para ver se as IaaS recomendam você para os clientes.
- [Vídeo original](https://www.instagram.com/reel/DhPrxZDgPIV/) · Fala · 0:09–0:13
  > Ele simula dúvidas reais de compra e checa se os robôs erraram seu preço ou indicaram
- [Vídeo original](https://www.instagram.com/reel/DhPrxZDgPIV/) · Fala · 0:13–0:15
  > concorrentes.
- [Vídeo original](https://www.instagram.com/reel/DhPrxZDgPIV/) · Fala · 0:15–0:19
  > Depois entrega uma lista com os ajustes que você precisa fazer no site para aparecer
- [Vídeo original](https://www.instagram.com/reel/DhPrxZDgPIV/) · Fala · 0:19–0:20
  > nas respostas.
- [Vídeo original](https://www.instagram.com/reel/DhPrxZDgPIV/) · Fala · 0:20–0:22
  > Serve para quem vende software.
- [Vídeo original](https://www.instagram.com/reel/DhPrxZDgPIV/) · Texto na imagem · 0:15
  > OPENAEO

Descobre se IAs
0. recomendam o seu
produto

PIN Checa se IAs erram seus
preços e recursos

Gera plano ranqueado de
correções e páginas

AR

me

(Pradaropensource
- [Vídeo original](https://www.instagram.com/reel/DhPrxZDgPIV/) · Legenda da publicação
  > Quando alguém pede indicação no ChatGPT ou no Perplexity, o seu produto aparece? O OpenAEO é uma ferramenta de código aberto que audita como os grandes modelos de IA enxergam a sua marca e entrega os passos para melhorar suas citações. Comenta AUDITORIA que eu te mando o link no direct.

#opensource #github #programacao #aeo #chatgpt #marketing #saas
