---
id: "0269d6ae-4fad-48c0-b150-52448284117a"
titulo: "Correlacionamento de código de rastreamento via OCR ou busca no banco"
categoria: "Integração de sistemas"
prioridade: "media"
tipo: "ideia"
etiquetas: ["Integração de APIs", "Rastreamento", "Conversão", "WhatsApp Business API", "Meta Pixel"]
versao: 1
atualizado_em: "2027-01-02T08:50:28.542079+00:00"
---

# Correlacionamento de código de rastreamento via OCR ou busca no banco

Automatizar a identificação da conversão real através da extração do identificador da mensagem recebida e match com registro pré-criado, enviando dados para plataformas de anúncios.

## Como aplicar

1. Capturar mensagem recebida no WhatsApp Business
2. Aplicar regex ou OCR para extrair código de protocolo
3. Buscar código no banco de dados de identificadores
4. Confirmar correspondência entre mensagem e visita anterior
5. Disparar evento de conversão para Meta/Google via API ou CRM

## Quando usar

- Para otimizar campanhas com dados reais de conversão
- Quando se precisa de atribuição multi-touch
- Em integração entre WhatsApp Business e ferramentas de mídia paga
- Para validar ROI de campanhas de tráfego

## Cuidados

- Depende da estrutura fixa da mensagem
- Pode falhar se usuário modificar texto
- Requer permissões de API robustas
- Latência pode impactar tempo real da atribuição

## De onde veio

- [Vídeo original](https://www.instagram.com/reel/DhqrIdWTCyu/) · Fala · 1:27–1:35
  > No momento que a pessoa manda a mensagem, o meu sistema vai pegar essa mensagem, vai extrair esse código, vai buscar no meu banco de dados esse código armazenado anteriormente,
- [Vídeo original](https://www.instagram.com/reel/DhqrIdWTCyu/) · Fala · 1:35–1:42
  > quando ele foi gerado e vai fazer um match ali. Então, ele vai dizer, opa, esse identificador aqui é desse telefone que acabou de mandar essa mensagem aqui.
- [Vídeo original](https://www.instagram.com/reel/DhqrIdWTCyu/) · Fala · 1:42–1:50
  > A partir desse momento, eu faço o envio da conversão de lead, por exemplo, ou iniciou uma conversa, alguma coisa nesse sentido para as plataformas de tráfilo.
- [Vídeo original](https://www.instagram.com/reel/DhqrIdWTCyu/) · Legenda da publicação
  > Contar o clique no botão do WhatsApp como conversão deixa a sua campanha mais burra.

A pessoa clicou, mas você não sabe quem ela é, se mandou mensagem, se qualificou ou se comprou. E a plataforma de tráfego aprende com isso.

O caminho que eu uso:

→ A pessoa entra na página e ganha um identificador, tipo um RG virtual.
→ Esse código fica no seu banco de dados, junto com a navegação dela.
→ O script acha os botões do WhatsApp e coloca o código na mensagem, como protocolo de atendimento.
→ A mensagem chega, o sistema busca o código no banco e dá match com o telefone.
→ Aí você envia o lead, o …
