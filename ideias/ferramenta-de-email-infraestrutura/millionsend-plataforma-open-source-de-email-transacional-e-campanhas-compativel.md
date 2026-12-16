---
id: "7f5e60e5-9a71-464f-acd5-1e1e00deed3d"
titulo: "MillionSend: plataforma open-source de email transacional e campanhas compatível com Resend na AWS SES"
categoria: "Ferramenta de email / Infraestrutura"
prioridade: "alta"
tipo: "ideia"
etiquetas: ["email", "aws", "opensource", "resend-alternative", "self-hosted", "transacional"]
versao: 1
atualizado_em: "2026-11-22T20:36:19.408911+00:00"
repositorio: "https://github.com/MillionSend/millionsend"
---

# MillionSend: plataforma open-source de email transacional e campanhas compatível com Resend na AWS SES

Substituir serviços de email transacional pagos (como Resend) por uma solução self-hosted na própria AWS SES, reduzindo custos e mantendo compatibilidade de API.

## Como aplicar

1. Implantar MillionSend na própria AWS via Docker (um comando)
2. Configurar credenciais AWS SES
3. Migrar do Resend alterando apenas duas variáveis de ambiente
4. Usar painel para criar templates, agendar envios e monitorar

## Quando usar

- Quando quiser reduzir custos de email transacional
- Quando precisar de painel em português para gerenciar emails
- Quando quiser migrar do Resend com mínima alteração de código

## Cuidados

- Requer conta AWS e configuração de SES
- Necessita conhecimento básico de Docker e AWS
- Versão self-hosted exige manutenção da infraestrutura

## Repositório

[MillionSend/millionsend](https://github.com/MillionSend/millionsend) · 288 estrelas

> Encontrado por busca pelo nome citado no vídeo; confira se é o projeto certo.

The open-source email platform — self-host on your own AWS SES, or use the cloud. Resend-compatible API.

MillionSend é uma plataforma open-source para envio de emails transacionais e campanhas, projetada para ser auto-hospedada na AWS SES, substituindo serviços pagos como Resend, mantendo a compatibilidade de API. Oferece funcionalidades como lista de supressão, métricas, webhooks, templates e SMTP relay.

### Como usar

1. Em um diretório vazio, execute o comando de configuração para iniciar o assistente.
2. Siga o assistente para gerar variáveis de ambiente e, opcionalmente, provisionar recursos da AWS.
3. Inicie o serviço usando o comando de docker compose.

### Requisitos

- AWS SES
- Docker e Docker Compose
- NPM/Node.js (para uso do CLI de setup)

### Vale a pena?

Serve para reduzir custos de envio de email transacional migrando de serviços pagos (como Resend) para uma solução self-hosted na AWS SES. Vale a pena guardar se a economia de custo e o controle de dados em infraestrutura própria forem prioritários.

## De onde veio

- [Vídeo original](https://www.instagram.com/reel/Df4x2g4j1_u/) · Fala · 0:00–0:04
  > Uma alternativa open source ao Resend rodando na sua própria AWS.
- [Vídeo original](https://www.instagram.com/reel/Df4x2g4j1_u/) · Fala · 0:04–0:11
  > Esse repositório entrega uma plataforma completa de email pra você colocar no ar com um comando via docker.
- [Vídeo original](https://www.instagram.com/reel/Df4x2g4j1_u/) · Fala · 0:11–0:17
  > Ele conecta direto no seu AWS SES que custa centavos e tem a mesma API do Resend.
- [Vídeo original](https://www.instagram.com/reel/Df4x2g4j1_u/) · Fala · 0:17–0:20
  > Dá pra migrar trocando só duas linhas de configuração.
- [Vídeo original](https://www.instagram.com/reel/Df4x2g4j1_u/) · Fala · 0:20–0:24
  > Tem envio em massa, templates e painel em português.
- [Vídeo original](https://www.instagram.com/reel/Df4x2g4j1_u/) · Fala · 0:24–0:29
  > Se você cria a EPSI que é parar de pagar caro por email transacional, vale testar.
- [Vídeo original](https://www.instagram.com/reel/Df4x2g4j1_u/) · Texto na imagem · 0:15
  > D HI:D TypeScript

O QUE DÁ PRA FAZER

Dispara emails em massa
via AWS SES

Migra dados e templates
do Resend

Agenda envios para
IVA contatos etópicos
- [Vídeo original](https://www.instagram.com/reel/Df4x2g4j1_u/) · Texto na imagem · 0:30
  > MillionSend

The open-source email platform. Send one. Send a million.

Self-host on your own AWS SES, or use the hosted cloud. Resend-
compatible API — migrating means changing two environment
variables, not rewriting your integration.

Emals

Features

Feature Status Notes

Emails API Send, batch, get, cancel — same

Idempotency-Key header

Idi te y
linda) dedupes retried sends.

Create and revoke ns. keys from
the dashboard, with last-used
tracking.

Hard bounces and complaints
suppressed automatically; review
- [Vídeo original](https://www.instagram.com/reel/Df4x2g4j1_u/) · Legenda da publicação
  > Uma plataforma completa de emails transacionais e campanhas para você rodar na sua própria infraestrutura da AWS. Ela é compatível com o Resend e vem com painel em português e assistente de instalação rápida. O link tá na bio: procura EMAIL no site.

#email #aws #opensource #github #dev #programacao #backend
