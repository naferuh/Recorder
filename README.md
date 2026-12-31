# Recorder

Gravador portable para Windows 10/11 x64, visual moderno com abas superiores.

## Funções
- **Aplicação**: grava um aplicativo ou jogo aberto, só a janela, com codificação por hardware.
- **Tela**: área redimensionável com moldura estilo oCam. A moldura some ao gravar e não aparece no vídeo.
- **Mídia**: reconhece o vídeo aberto em navegadores (incluindo Firefox/Tor e Chromium) e players pelo elemento de vídeo da árvore de acessibilidade do Windows, pela tela cheia real ou pelo movimento real dos pixels quando o navegador não expõe o elemento. Grava exatamente a área do vídeo, aguardando os comandos do player sumirem. Vídeo vertical num player horizontal (ou o contrário) tem as barras pretas ou brancas do player detectadas pelos pixels, com confirmação em duas capturas, e recortadas: grava só o conteúdo real, inclusive em tela cheia. Sem estimar altura de barra ou comandos; a lista aparece na hora e o reconhecimento tem timeout com botão Cancelar, sem travar o app.
- **Áudio**: sistema, microfone ou ambos, em WAV.

Ao selecionar a fonte, uma moldura vermelha externa mostra exatamente a área que será gravada e acompanha continuamente mover, redimensionar e entrar/sair de tela cheia, sempre sobre a área precisa do vídeo. Ela some ao começar a gravar.

Cada aba tem qualidade própria: Ultra, Alta, Média, Baixa ou Personalizada. Nas abas de vídeo dá para ativar/desativar o áudio antes e durante a gravação e incluir microfone.

Se uma forma de captura falhar ao iniciar, inclusive com exceção imediata, o Recorder tenta as próximas automaticamente: hardware, sem áudio, software a 30fps e sem áudio. O log detalhado de cada tentativa fica em `%AppData%\Recorder\recorder.log`.

Pasta de salvamento global, tema escuro por padrão com opção claro. Fechar a janela minimiza para a bandeja; pelo ícone da bandeja dá para abrir, verificar atualizações no GitHub e sair.

## Requisitos
- Windows 10/11 x64
- Microsoft Visual C++ Redistributable x64 (a maioria dos PCs já tem)

## Atualização
Botão direito no ícone da bandeja, Verificar atualizações no GitHub. O próprio Recorder baixa o pacote da release mais recente de `naferuh/Recorder`, substitui o executável, apaga sobras e reabre. Nenhum zip manual. É um executável único: uma `ScreenRecorderLib.dll` solta na mesma pasta é sobra de versão antiga, pode ser incompatível e derrubar a gravação; o Recorder pré-carrega a DLL x64 que vai dentro dele antes de qualquer janela, apaga essa sobra no arranque e na atualização sem tocar nos outros arquivos da pasta, e grava com a cópia embutida, sem exigir fechar e reabrir.
