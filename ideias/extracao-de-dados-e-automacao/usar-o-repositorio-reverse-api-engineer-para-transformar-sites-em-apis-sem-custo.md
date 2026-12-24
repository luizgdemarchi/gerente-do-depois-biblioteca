---
id: "8af5aa8d-e0af-44f5-8e78-ba03e1a83315"
titulo: "Usar o repositório Reverse API Engineer para transformar sites em APIs sem custo de API oficial"
categoria: "Extração de dados e automação"
prioridade: "alta"
tipo: "ideia"
etiquetas: ["Reverse API Engineer", "API", "agente de IA", "GitHub", "scraping"]
versao: 1
atualizado_em: "2026-12-24T22:25:53.648604+00:00"
repositorio: "https://github.com/kalil0321/reverse-api-engineer"
---

# Usar o repositório Reverse API Engineer para transformar sites em APIs sem custo de API oficial

Transformar qualquer site em uma API limpa, mesmo que o site não tenha uma API nativa, usando um agente de IA que navega pelo site e descobre como se comunicar com o backend, permitindo extrair dados quase de qualquer site, incluindo os com login.

## Como aplicar

1. Acessar o repositório GitHub chamado Reverse API Engineer
2. Informar o site alvo e quais dados deseja extrair
3. Deixar o agente de IA navegar pelo site e descobrir a comunicação com o backend
4. Usar a API limpa gerada para consumir os dados

## Quando usar

- Precisar extrair dados de sites que não oferecem API oficial
- Evitar pagar por ferramentas de scraping ou assinaturas de API mensais
- Coletar dados de sites que exigem login, navegando no Chrome do usuário
- Lidar com sites que mudam frequentemente o design, já que a solução não depende do visual

## Cuidados

- A IA conectada ao repositório pode ter custos separados, embora o repositório seja gratuito
- Alguns sites podem bloquear robôs, então é preciso conferir os termos de uso antes
- Depende da capacidade do agente de navegar no site alvo

## Repositório

[kalil0321/reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer) · 9434 estrelas

> Encontrado por busca pelo nome citado no vídeo; confira se é o projeto certo.

Reverse engineer any website into a typed API client. Works with Claude Code, Codex, Cursor and OpenCode.

O Reverse API Engineer transforma sites comuns em APIs limpas e tipadas, mesmo quando não existe uma API oficial. Ele navega pelo site — manualmente ou por meio de um agente de IA — captura o tráfego de rede em um arquivo HAR e usa um modelo de linguagem para gerar um cliente de API funcional em várias linguagens de programação. Isso permite extrair dados de praticamente qualquer site, incluindo páginas que exigem login e sessões existentes.

### Como usar

1. Instale a ferramenta com um gerenciador de pacotes Python compatível.
2. Inicie a execução e informe o endereço do site e o objetivo desejado, como buscar vagas ou listar imóveis.
3. Selecione o modo de operação: manual, para você controlar o navegador, ou agente, para uma IA navegar sozinha.
4. Navegue pelo site e realize as interações necessárias enquanto o tráfego de rede é capturado.
5. Encerre a captura quando tiver acessado os dados alvo.
6. Aguarde a geração automática do cliente de API e do exemplo de uso na linguagem escolhida.
7. Utilize o cliente gerado para consultar os endpoints do site de forma programática.

### Requisitos

- Python 3.11 ou superior.
- Node.js 20.19 ou superior para modos de agente baseados em navegador.
- Navegador Chrome ou Chromium para manter sessões e cookies existentes.
- Playwright para captura de tráfego no modo manual ou automatizado.
- Acesso a um modelo de linguagem configurado para gerar o cliente de API.
- Sistema operacional Linux, macOS Apple Silicon ou Windows de 64 bits.

### Vale a pena?

É útil para criar rapidamente clientes de API a partir de sites sem documentação oficial, facilitando automações, extração de dados e integrações. Vale a pena guardar para quem precisa consumir informações de páginas que não oferecem API pública, especialmente quando há login envolvido, desde que o uso respeite os termos de cada site e as limitações técnicas de cada plataforma.

## De onde veio

- [Vídeo original](https://www.instagram.com/reel/DhRFhN6hN9C/) · Fala · 0:00–0:03
  > Esse repositório do GitHub acabou de matar a necessidade de pagar por API, porque ele
- [Vídeo original](https://www.instagram.com/reel/DhRFhN6hN9C/) · Fala · 0:03–0:08
  > transforma qualquer site numa API mesmo que não tenha uma, ele se chama Reverse API Engineer,
- [Vídeo original](https://www.instagram.com/reel/DhRFhN6hN9C/) · Fala · 0:08–0:10
  > e o repositório é totalmente gratuito.
- [Vídeo original](https://www.instagram.com/reel/DhRFhN6hN9C/) · Fala · 0:10–0:15
  > Normalmente pra tirar dados de um site você paga por uma ferramenta de scraping ou toce
- [Vídeo original](https://www.instagram.com/reel/DhRFhN6hN9C/) · Fala · 0:15–0:16
  > pra ela ter a API própria.
- [Vídeo original](https://www.instagram.com/reel/DhRFhN6hN9C/) · Fala · 0:16–0:19
  > Com esse aqui, só passar o site e dizer quais dados você quer.
- [Vídeo original](https://www.instagram.com/reel/DhRFhN6hN9C/) · Fala · 0:19–0:24
  > Aí um agente de A navega pelo site e descobre por você como conversar com o backend dele.
- [Vídeo original](https://www.instagram.com/reel/DhRFhN6hN9C/) · Fala · 0:24–0:29
  > A partir disso ele monta uma API limpa e você puxa os dados de quase qualquer
- [Vídeo original](https://www.instagram.com/reel/DhRFhN6hN9C/) · Fala · 0:29–0:30
  > site.
- [Vídeo original](https://www.instagram.com/reel/DhRFhN6hN9C/) · Fala · 0:30–0:34
  > Dá pra usar até em site que pede o login porque ele navega no seu Chrome, e ele não depende
- [Vídeo original](https://www.instagram.com/reel/DhRFhN6hN9C/) · Fala · 0:34–0:36
  > do visual, então o site pode mudar o design.
- [Vídeo original](https://www.instagram.com/reel/DhRFhN6hN9C/) · Legenda da publicação
  > Comenta API que eu te mando o link do repositório.

O Reverse API Engineer é um repositório gratuito do GitHub que transforma um site numa API, mesmo que ele não tenha uma. Você passa o site, diz quais dados quer, e um agente de IA navega por ele e descobre como conversar com o backend.

A partir disso, ele monta uma API limpa para você puxar os dados. Dá para usar até em site que pede login, porque ele navega no seu Chrome.

Só lembre: o repositório é grátis, mas a IA que você conectar pode ser cobrada. E alguns sites bloqueiam robôs, então confira os termos de uso antes.

#inteligenciaartifi…
