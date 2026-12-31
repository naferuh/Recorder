# Recorder

Gravador portable para Windows 10/11 x64, visual moderno com abas superiores.

## Funções
- **Aplicação**: grava um aplicativo ou jogo aberto, só a janela, com codificação por hardware.
- **Tela**: área redimensionável com moldura estilo oCam. A moldura some ao gravar e não aparece no vídeo.
- **Mídia**: reconhece o vídeo aberto em navegadores (incluindo Firefox/Tor e Chromium) e players pelo elemento de vídeo da árvore de acessibilidade do Windows, pela tela cheia real ou pelo movimento real dos pixels quando o navegador não expõe o elemento. Grava exatamente a área do vídeo, aguardando os comandos do player sumirem. Vídeo vertical num player horizontal (ou o contrário) tem as barras pretas ou brancas do player detectadas pelos pixels, com confirmação em duas capturas, e recortadas: grava só o conteúdo real, inclusive em tela cheia. Sem estimar altura de barra ou comandos; a lista aparece na hora e o reconhecimento tem timeout com botão Cancelar, sem travar o app.
- **Áudio**: sistema, microfone ou ambos, em WAV.

Ao selecionar a fonte, uma moldura vermelha externa mostra exatamente a área que será gravada e acompanha continuamente mover, redimensionar e entrar/sair de tela cheia, sempre sobre a área precisa do vídeo. Ao começar a gravar, só a moldura some: o Recorder continua aberto e visível em todas as abas, inclusive Mídia, para pausar, parar e ligar/desligar o áudio sem ir à bandeja.

Cada aba tem qualidade própria: Ultra, Alta, Média, Baixa ou Personalizada. Nas abas de vídeo dá para ativar/desativar o áudio antes e durante a gravação e incluir microfone.

Se uma forma de captura falhar ao iniciar, inclusive com exceção imediata, o Recorder tenta as próximas automaticamente: hardware, sem áudio, software a 30fps e sem áudio. Se uma tentativa começar mas não escrever quadro nenhum, ele troca de tentativa sozinho em poucos segundos em vez de fingir que grava. O log detalhado de cada tentativa, com quadros escritos/descartados e tamanho do arquivo, fica em `%AppData%\Recorder\recorder.log`.

## Correção do stride NV12 (v1.5.4)
O vídeo gravado saía diagonal porque o NV12 usava stride alinhado a 16 bytes (largura 264 virava linha de 272) e o codificador lia as linhas como compactas, deslocando cada linha. Agora o NV12 é compacto, sem padding: stride exatamente igual à largura par, tamanho de sample `largura*altura*3/2`, e `MF_MT_DEFAULT_STRIDE`/`MF_MT_SAMPLE_SIZE` declarando esses mesmos valores.

## Correção do AddBuffer (v1.5.3)
As interfaces COM `IMFSample` e `IMFMediaType` agora trazem os 30 métodos de `IMFAttributes` achatados na ordem da vtable nativa: herança de interface COM no interop gerenciado não deslocava os métodos próprios, `AddBuffer` caía num slot de atributo e o Media Foundation respondia `0xC00D36E6` (MF_E_ATTRIBUTENOTFOUND), impedindo qualquer gravação.

## Correção da captura (v1.5.2)
A textura de cada quadro capturado agora é obtida por QueryInterface direto no ponteiro da superfície WinRT (IIDs conferidos na documentação da Microsoft) e as chamadas Direct3D do quadro vão pela vtable, sem cast gerenciado: o cast anterior lançava "Specified cast is not valid" em todo quadro e nenhuma gravação começava. O log registra o erro inteiro, com tipo e pilha, na primeira ocorrência.

## Desempenho da gravação (v1.5.1)
A captura só processa um quadro a cada intervalo do fps escolhido (o monitor pode entregar 144 quadros/s; os extras caem antes de qualquer cópia), converte direto da textura da GPU para NV12, formato nativo do codificador H.264 por hardware, em buffers reutilizáveis e sem fila: quadro atrasado é descartado, nunca acumulado. Resolução, fps e bitrate têm tetos (2560x1440, 60fps até 1080p, ~0,18 bit/pixel) para o preset Ultra não travar o PC inteiro. Com escala 100%, a saída usa os pixels nativos da área, mesmo com a escala do Windows em 125%/150%. O cursor é definido uma vez ao iniciar e nunca alternado durante a gravação. Reconhecimento de mídia e moldura param de trabalhar enquanto grava.

Pasta de salvamento global, tema escuro por padrão com opção claro. Fechar a janela minimiza para a bandeja; pelo ícone da bandeja dá para abrir, verificar atualizações no GitHub e sair.

## Requisitos
- Windows 10/11 x64
- Nenhuma biblioteca externa: captura e codificação usam só APIs do próprio Windows (Windows.Graphics.Capture + Media Foundation), sem DLL de terceiros e sem Visual C++ Redistributable.

## Atualização
Botão direito no ícone da bandeja, Verificar atualizações no GitHub. O próprio Recorder baixa o pacote da release mais recente de `naferuh/Recorder`, substitui o executável, apaga sobras e reabre. Nenhum zip manual. É um executável único x64: uma `ScreenRecorderLib.dll` solta na mesma pasta é sobra de versão antiga (o motor atual não usa essa biblioteca) e é apagada no arranque e na atualização, sem tocar nos outros arquivos da pasta.
