# Recorder

Gravador portable para Windows 10/11 x64, visual moderno com abas superiores.

## Funções

- **Aplicação**: grava um aplicativo ou jogo aberto, só a janela, com codificação por hardware.
- **Tela**: área redimensionável com moldura estilo oCam. A moldura some ao gravar e não aparece no vídeo.
- **Mídia**: detecta a janela Picture-in-Picture do Edge e do Firefox/Tor e grava por ela, sem extensão. O PiP entra primeiro na lista e já fica selecionado; um escudo transparente sobre a janela impede que o mouse acorde os comandos do player. Vídeo protegido por DRM não pode ser capturado direto; nesse caso o Recorder avisa.
- **Áudio**: sistema, microfone ou ambos, em WAV.

Ao selecionar a fonte, uma moldura vermelha externa mostra exatamente a área que será gravada e acompanha continuamente mover, redimensionar e entrar/sair de tela cheia, sempre sobre a área precisa do vídeo. Ao começar a gravar, só a moldura some: o Recorder continua aberto e visível em todas as abas, inclusive Mídia, para pausar, parar e ligar/desligar o áudio sem sair da interface.

Cada aba tem qualidade própria: Ultra, Alta, Média, Baixa ou Personalizada. Nas abas de vídeo dá para ativar/desativar o áudio antes e durante a gravação e incluir microfone.

Se uma forma de captura falhar ao iniciar, inclusive com exceção imediata, o Recorder tenta as próximas automaticamente: hardware, sem áudio, software a 30fps e sem áudio. Se uma tentativa começar mas não escrever quadro nenhum, ele troca de tentativa sozinho em poucos segundos em vez de fingir que grava. O log detalhado de cada tentativa, com quadros escritos/descartados e tamanho do arquivo, fica em `%AppData%\Recorder\recorder.log`.

## Correção do stride NV12 (v1.5.4)

O vídeo gravado saía diagonal porque o NV12 usava stride alinhado a 16 bytes (largura 264 virava linhas de 272) e o encoder lia as linhas tortas. Agora o stride é exatamente a largura e os planos Y e UV são copiados linha a linha, sem padding. A codificação continua na GPU.

## Correção do AddBuffer (v1.5.3)

As interfaces COM `IMFSample` e `IMFMediaType` agora trazem os 30 métodos de `IMFAttributes` achatados na vtable antes dos métodos próprios, como no Windows. Antes o `AddBuffer` caía no slot errado e o encoder recusava todos os quadros (`0x80070057`).

## Correção da captura (v1.5.2)

A textura de cada quadro capturado agora é obtida por QueryInterface direto no ponteiro da superfície, sem passar por `IMFGetService`/`MFGetService`, que falhava silenciosamente e fazia a gravação cair para a captura por CPU. Com isso o caminho rápido da GPU (captura e codificação sem sair da placa) volta a ser o padrão.

## Desempenho da gravação (v1.5.1)

A captura só processa um quadro a cada intervalo do fps escolhido (o monitor pode entregar 144 quadros/s mesmo gravando a 30), os carimbos de tempo são relativos ao primeiro quadro e o encoder por hardware usa taxa de bits variável com qualidade constante. Se a codificação por hardware falhar no meio da gravação, o Recorder troca para software sozinho e avisa na barra de status, em vez de descartar o vídeo.

Pasta de salvamento global, tema escuro por padrão com opção claro. Fechar pelo X fecha o Recorder completamente; não há bandeja.

## Requisitos

- Windows 10/11 x64
- Nenhuma biblioteca externa: captura e codificação usam só APIs do próprio Windows (Windows.Graphics.Capture e Media Foundation). Se a placa não tiver encoder por hardware, cai para software automaticamente.

## Atualização

A atualização é feita dentro do próprio app. O Recorder baixa o pacote novo do GitHub, confere o tamanho e o SHA-256, troca o executável e reinicia já na versão nova. Se a atualização falhar, a versão atual continua intacta.

## Picture-in-Picture sem extensão (v1.6.2)

A aba Mídia agora detecta a janela Picture-in-Picture do Edge e do Firefox/Tor e grava por ela sem exigir a extensão companheira. A gravação começa imediatamente e um escudo transparente sobre a janela impede que o mouse acorde os comandos do player. Limites: comandos que já estiverem visíveis podem aparecer, as legendas dependem do que o PiP mostra, conteúdo protegido por DRM pode não ser capturado e a qualidade acompanha o tamanho da janela PiP — janela maior, imagem melhor.

## Correção da detecção do PiP do Edge (v1.6.3)

A 1.6.3 corrige a detecção do Picture-in-Picture do Edge, que não aparecia como mídia na aba e fazia a gravação ir para a janela do navegador. Agora o PiP entra primeiro na lista e já fica selecionado. Se a detecção falhar, o log de diagnóstico registra o que foi encontrado para ajudar a investigar.

## Menos delay, atalhos trocáveis e sem bandeja (v1.7.0)

A 1.7.0 reduz o delay ao gravar, corrige o escudo do PiP e faz o áudio tentar ignorar o equalizador do Windows. Os atalhos são trocáveis na interface, com padrão Ctrl+Alt+R, Ctrl+Alt+P e Ctrl+Alt+M. Também ganha play e pause da mídia pela própria interface, atualização dentro do app e fechamento completo pelo X, sem bandeja. A extensão antiga foi removida.

Limites: o equalizador só fica fora se o Windows e o driver aceitarem a captura raw; o play e pause podem cair para a sessão de mídia atual do Windows; e um comando que já estiver visível no clique entra no começo da gravação.

## Mouse sobre o PiP e aba Configurações (v1.7.1)

Na 1.7.1 o mouse passa normal sobre o PiP sem acordar os comandos do player, e o play e pause da mídia ficam ativos durante a gravação. A nova aba Configurações reúne atalhos, tema, pasta de salvamento e atualização. A interface ganhou botões arredondados, pílulas de áudio, microfone e mouse, menus superiores inclinados e textos limpos.

Limite do equalizador: a captura raw é pedida e o log diz o caminho usado, mas se o efeito estiver aplicado antes do ponto que o Windows entrega, não há como tirá-lo sem desligar o equalizador.

## Interface sem corte e áudio por processo (v1.7.2)

A 1.7.2 deixa a interface sem corte: pílulas menores com o texto em cima, abas sem canto cortado, atalhos e campos personalizados seguindo o tema, lista que atualiza sozinha, tempo maior com luz de estado e pause e pasta em ícone. Também corrige a ativação do áudio por processo.

A causa de o áudio por processo não ativar era um erro nosso, já corrigido. Com isso, a captura raw e o comportamento do equalizador agora serão testados de verdade.

## Correção do crash ao gravar (v1.7.3)

A 1.7.3 corrige o crash ao gravar: a causa foi encontrada e corrigida. A mídia agora é só PiP, a lista desativa durante a gravação, a atualização foi corrigida, o layout foi rearranjado, as abas perderam o contorno branco e a aba passou a se chamar Aplicativo.

## Áudio por processo e interface formal (v1.7.4)

A 1.7.4 corrige a ativação do áudio por processo, deixa a interface mais formal, revisa os temas, aumenta o escudo do PiP e mostra o status Vídeo Salvo ao terminar.

## Atualização e áudio por processo refeito (v1.7.5)

A 1.7.5 corrige a atualização para não dar erro, refaz o áudio por processo, corrige o pico inicial do áudio e ajusta a interface.
