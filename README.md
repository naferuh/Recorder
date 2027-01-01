# Recorder

Gravador portable para Windows 10/11 x64, visual moderno com abas superiores.

## Funções

- **Aplicação**: grava um aplicativo ou jogo aberto, só a janela, com codificação por hardware.
- **Tela**: área redimensionável com moldura estilo oCam. A moldura some ao gravar e não aparece no vídeo.
- **Mídia**: com a extensão companheira instalada no navegador, grava o vídeo da aba direto da fonte, sem os controles do player e sem a página ao redor, em qualquer resolução e mesmo com a aba minimizada ou em segundo plano. Vídeo protegido por DRM não pode ser capturado direto; nesse caso o Recorder avisa.
- **Áudio**: sistema, microfone ou ambos, em WAV.

Ao selecionar a fonte, uma moldura vermelha externa mostra exatamente a área que será gravada e acompanha continuamente mover, redimensionar e entrar/sair de tela cheia, sempre sobre a área precisa do vídeo. Ao começar a gravar, só a moldura some: o Recorder continua aberto e visível em todas as abas, inclusive Mídia, para pausar, parar e ligar/desligar o áudio sem ir à bandeja.

Cada aba tem qualidade própria: Ultra, Alta, Média, Baixa ou Personalizada. Nas abas de vídeo dá para ativar/desativar o áudio antes e durante a gravação e incluir microfone.

Se uma forma de captura falhar ao iniciar, inclusive com exceção imediata, o Recorder tenta as próximas automaticamente: hardware, sem áudio, software a 30fps e sem áudio. Se uma tentativa começar mas não escrever quadro nenhum, ele troca de tentativa sozinho em poucos segundos em vez de fingir que grava. O log detalhado de cada tentativa, com quadros escritos/descartados e tamanho do arquivo, fica em `%AppData%\Recorder\recorder.log`.

## Mídia direta pela extensão companheira (v1.6.1)

A 1.6.1 corrige o layout da aba Mídia, com o botão Instalar extensão visível e textos sem corte, além de deixar a extensão mais confiável.

A captura de janela com a aba Mídia no primeiro plano funciona. O caminho principal é a mídia direta pela extensão: sem controles, sem a página ao redor e com o áudio sincronizado por baixo dos comandos. A aba Mídia só grava direto quando a extensão confirma que pegou a fonte; se não pegar, mostra o erro em vez de fingir.

A extensão é instalada uma vez por navegador/perfil: clique em **Instalar extensão** na aba Mídia, arraste a pasta da extensão para a página de extensões do navegador e ative o modo desenvolvedor se o navegador pedir. Depois disso, abra o vídeo, volte ao Recorder e a aba Mídia reconhece a mídia sozinha.

A gravação direta é validada antes de ser dada como salva: o Recorder confere se o arquivo final tem vídeo e áudio de verdade. Se a fonte cair no meio, o que já foi gravado é preservado.

## Correção do stride NV12 (v1.5.4)

O vídeo gravado saía diagonal porque o NV12 usava stride alinhado a 16 bytes (largura 264 virava linhas de 272) e o encoder lia as linhas tortas. Agora o stride é exatamente a largura e os planos Y e UV são copiados linha a linha, sem padding. A codificação continua na GPU.

## Correção do AddBuffer (v1.5.3)

As interfaces COM `IMFSample` e `IMFMediaType` agora trazem os 30 métodos de `IMFAttributes` achatados na vtable antes dos métodos próprios, como no Windows. Antes o `AddBuffer` caía no slot errado e o encoder recusava todos os quadros (`0x80070057`).

## Correção da captura (v1.5.2)

A textura de cada quadro capturado agora é obtida por QueryInterface direto no ponteiro da superfície, sem passar por `IMFGetService`/`MFGetService`, que falhava silenciosamente e fazia a gravação cair para a captura por CPU. Com isso o caminho rápido da GPU (captura e codificação sem sair da placa) volta a ser o padrão.

## Desempenho da gravação (v1.5.1)

A captura só processa um quadro a cada intervalo do fps escolhido (o monitor pode entregar 144 quadros/s mesmo gravando a 30), os carimbos de tempo são relativos ao primeiro quadro e o encoder por hardware usa taxa de bits variável com qualidade constante. Se a codificação por hardware falhar no meio da gravação, o Recorder troca para software sozinho e avisa na barra de status, em vez de descartar o vídeo.

Pasta de salvamento global, tema escuro por padrão com opção claro. Fechar a janela minimiza para a bandeja; pelo ícone da bandeja dá para reabrir, gravar/pausar/parar e sair.

## Requisitos

- Windows 10/11 x64
- Nenhuma biblioteca externa: captura e codificação usam só APIs do próprio Windows (Windows.Graphics.Capture e Media Foundation). Se a placa não tiver encoder por hardware, cai para software automaticamente.

## Atualização

Botão direito no ícone da bandeja: **Verificar atualizações**. O Recorder baixa o pacote novo do GitHub, confere o tamanho e o SHA-256, troca o executável e reinicia já na versão nova. Se a atualização falhar, a versão atual continua intacta.

## Picture-in-Picture sem extensão (v1.6.2)

A aba Mídia agora detecta a janela Picture-in-Picture do Edge e do Firefox/Tor e grava por ela sem exigir a extensão companheira. A gravação começa imediatamente e um escudo transparente sobre a janela impede que o mouse acorde os comandos do player. Limites: comandos que já estiverem visíveis podem aparecer, as legendas dependem do que o PiP mostra, conteúdo protegido por DRM pode não ser capturado e a qualidade acompanha o tamanho da janela PiP — janela maior, imagem melhor.

## Correção da detecção do PiP do Edge (v1.6.3)

A 1.6.3 corrige a detecção do Picture-in-Picture do Edge, que não aparecia como mídia na aba e fazia a gravação ir para a janela do navegador. Agora o PiP entra primeiro na lista e já fica selecionado. Se a detecção falhar, o log de diagnóstico registra o que foi encontrado para ajudar a investigar.
