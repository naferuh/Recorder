# Recorder

Gravador portable para Windows 10/11 x64, visual moderno com abas superiores.

## Funções
- **Aplicação**: grava um aplicativo ou jogo aberto, só a janela, com codificação por hardware.
- **Tela**: área redimensionável com moldura estilo oCam. A moldura some ao gravar e não aparece no vídeo.
- **Mídia**: reconhece o próprio elemento de vídeo aberto em navegadores e players pela árvore de acessibilidade do Windows, mesmo em tela cheia, e grava exatamente esse elemento. Sem estimar altura de barra ou comandos; vídeos abertos sempre aparecem na lista; a gravação só usa o elemento reconhecido, sem recorte estimado.
- **Áudio**: sistema, microfone ou ambos, em WAV.

Ao selecionar a fonte, uma moldura vermelha externa mostra exatamente a área que será gravada. Ela some ao começar a gravar.

Cada aba tem qualidade própria: Ultra, Alta, Média, Baixa ou Personalizada. Nas abas de vídeo dá para ativar/desativar o áudio antes e durante a gravação e incluir microfone.

Se uma forma de captura falhar ao iniciar, inclusive com exceção imediata, o Recorder tenta as próximas automaticamente: hardware, sem áudio, software a 30fps e sem áudio. O log detalhado de cada tentativa fica em `%AppData%\Recorder\recorder.log`.

Pasta de salvamento global, tema escuro por padrão com opção claro. Fechar a janela minimiza para a bandeja; pelo ícone da bandeja dá para abrir, verificar atualizações no GitHub e sair.

## Requisitos
- Windows 10/11 x64
- Microsoft Visual C++ Redistributable x64 (a maioria dos PCs já tem)

## Atualização
Botão direito no ícone da bandeja, Verificar atualizações no GitHub. O próprio Recorder baixa o pacote da release mais recente de `naferuh/Recorder`, substitui o executável, apaga sobras e reabre. Nenhum zip manual.
