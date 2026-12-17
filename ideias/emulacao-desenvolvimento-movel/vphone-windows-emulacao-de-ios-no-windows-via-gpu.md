---
id: "9c7e16da-09a1-4f7b-b082-2e4e31b7b589"
titulo: "VPHONE-WINDOWS: Emulação de iOS no Windows via GPU"
categoria: "Emulação / Desenvolvimento móvel"
prioridade: "alta"
tipo: "ideia"
etiquetas: ["iOS", "Windows", "emulador", "GPU", "open source", "VPHONE-WINDOWS"]
versao: 1
atualizado_em: "2026-12-17T07:25:19.263154+00:00"
repositorio: "https://github.com/atomsprout/vphone-windows"
---

# VPHONE-WINDOWS: Emulação de iOS no Windows via GPU

Rodar um iPhone virtual completo em uma janela do Windows sem máquina virtual, utilizando a placa de vídeo para renderizar a interface, permitindo navegar no Safari, usar o mouse como toque e ouvir áudio, útil para desenvolvedores testarem apps iOS e entusiastas de emulação.

## Como aplicar

1. Obter o projeto VPHONE-WINDOWS (via link do GitHub compartilhado pelo autor)
2. Executar o emulador no Windows
3. Interagir com a interface usando mouse e teclado (mouse simula toques)
4. Navegar no Safari e testar aplicativos iOS

## Quando usar

- Teste de aplicativos iOS no Windows
- Experimentação com emulação de iOS sem hardware Apple
- Desenvolvimento multiplataforma que precise validar comportamento no iOS

## Cuidados

- Projeto ainda em fase inicial, pode apresentar bugs
- Requer GPU compatível para renderização
- Não substitui testes em dispositivo real para validação final

## Repositório

[atomsprout/vphone-windows](https://github.com/atomsprout/vphone-windows) · 2280 estrelas

> Encontrado por busca pelo nome citado no vídeo; confira se é o projeto certo.

Run full iOS as a windowed app on x86-64 Windows: an emulated virtual iPhone on QEMU, GPU-rendered through Vulkan.

O vphone-windows permite rodar um iPhone ou iPad virtual completo como aplicação de janela no Windows, usando a GPU da máquina para renderizar a interface iOS, com suporte a toque via mouse, áudio e interação de teclado, facilitando o desenvolvimento e teste de apps iOS.

### Como usar

1. Instalar as dependências necessárias, como MSYS2, Clang, Vulkan, SDL3 e as bibliotecas Apple‑gfx/Vulkan.
2. Gerar a imagem do iOS usando o script create‑vm.sh (geralmente feito em WSL2) e copiar o arquivo para a pasta do vphone-windows.
3. Compilar o projeto usando o Makefile ou script de build fornecido para Windows.
4. Executar o launcher (vphone.exe) que cria a janela do iOS no desktop.
5. Ajustar a resolução e a escala da janela conforme a necessidade.
6. Utilizar os atalhos de teclado (por exemplo, Ctrl+H para Home, Ctrl+L para lock) para controlar funções do telefone.
7. Interagir com o toque arrastando o mouse sobre a janela ou usando o teclado para entrada de texto.
8. Configurar volume, modo silencioso e outras opções nos menus Phone e View.
9. Verificar se há atualizações disponíveis através do menu Help > Check for updates.
10. Fechar a janela para desligar o iOS de forma limpa, ou usar Phone > Shut down.
11. Substituir a imagem do iOS se desejar usar outra versão, seguindo novamente o passo de geração da imagem.
12. Observar o desempenho: o scroll é fluido, mas abrir aplicativos pode ser lento.
13. Consultar a documentação para detalhes de compatibilidade de apps e jogos.
14. Monitorar o uso de CPU e GPU conforme indicado nos benchmarks.

### Requisitos

- Windows 10 ou 11 (64‑bit)
- GPU NVIDIA ou AMD com suporte a Vulkan e driver Metal2Vulkan
- Ambiente de compilação MSYS2 ou similar com Clang/Clang‑CL
- Bibliotecas SDL3, Apple‑gfx e SDK Vulkan instaladas
- Ferramentas de linha de comando (make, clang) e conhecimento básico de compilação
- Espaço em disco suficiente para a imagem do iOS (aproximadamente 10 GB)
- Conexão à internet para baixar dependências e atualizações

### Vale a pena?

Útil para desenvolvedores iOS que precisam testar rapidamente a UI e o toque sem usar um iPhone físico ou VM completa, porém a emulação ainda é lenta, consome recursos consideráveis e está em fase inicial, portanto vale a pena apenas se a necessidade de teste de interface for crítica.

## De onde veio

- [Vídeo original](https://www.instagram.com/reel/Dg17vcbxfXk/) · Fala · 0:00–0:04
  > Tem uma inteira do iPhone rodando em uma janela do Windows.
- [Vídeo original](https://www.instagram.com/reel/Dg17vcbxfXk/) · Fala · 0:04–0:07
  > Esse projeto emula o iOS direto no seu PC.
- [Vídeo original](https://www.instagram.com/reel/Dg17vcbxfXk/) · Fala · 0:07–0:13
  > Sem precisar de máquina virtual, Linux, ele usa a placa de vídeo para renderizar a tela.
- [Vídeo original](https://www.instagram.com/reel/Dg17vcbxfXk/) · Fala · 0:13–0:17
  > Dá para navegar no Safari, usar o mouse como toque e ouvir som.
- [Vídeo original](https://www.instagram.com/reel/Dg17vcbxfXk/) · Fala · 0:17–0:21
  > Serve para desenvolvedores testar em apps e curiosos por emulação.
- [Vídeo original](https://www.instagram.com/reel/Dg17vcbxfXk/) · Fala · 0:21–0:24
  > Comenta iPhone, que eu te mando o link no Direct.
- [Vídeo original](https://www.instagram.com/reel/Dg17vcbxfXk/) · Texto na imagem · 0:15
  > VPHONE-WINDOWS
[ k 1.945 ) PowerShell

=: Roda um iPhone virtual
E “completo no Windows

Controla a tela usando
toques com o mouse

' "| Emula modelos como
Hã iPhone 16 e iPhone Duo

vroda local

AR

m

(Dradaropensource
- [Vídeo original](https://www.instagram.com/reel/Dg17vcbxfXk/) · Legenda da publicação
  > Um projeto que coloca o sistema do iPhone rodando direto em uma janela no Windows, usando a GPU do computador para renderizar a interface. Ainda está em fase inicial, mas já permite navegar na web e interagir com o sistema usando mouse e teclado. Comenta IPHONE que eu te mando o link no direct.

#ios #windows #emulator #opensource #github #programacao #tecnologia
