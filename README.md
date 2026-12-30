# BrunoOS 0.1.8

Menu de jogos e aplicativos instalados no cartão SD da família Nintendo 3DS e 2DS. Versão experimental para Luma3DS. O menu continua disponível sem Wi-Fi.

## 0.1.8 • Biblioteca com carrossel

A tela de cima mostra o jogo selecionado e os títulos vizinhos, o tamanho quando disponível, a carga da bateria, o relógio, o sinal do Wi-Fi e o espaço usado e total do SD. A tela de toque reúne a busca, os atalhos e as categorias. A seleção pode incluir aplicativos além dos jogos. A categoria 3DS é a lista completa.

### Atualizar pelo Wi-Fi

1. Abra o BrunoOS no HOME com o Wi-Fi conectado e aperte **SELECT** ou toque em **Atualizar**. Confira **v0.1.8**.
2. Pressione **A** para abrir o auxiliar. Se ele mostrar 0.1.6 ou 0.1.7 na tela de cima, confira a versão do download na tela de baixo. O auxiliar e o ícone do HOME têm versões independentes.
3. Aperte **A** para baixar, espere a verificação e pressione **A** em **Instalar agora**. Mantenha o console ligado até o fim da gravação.
4. Pressione **A** para abrir e confira **BrunoOS 0.1.8** no alto da biblioteca.

### Ativar as capas

Toque em **Capas** e confirme com **A**. Depois pare em um jogo 3DS por alguns segundos. O BrunoOS primeiro tenta abrir o JPEG local. Se não existir e o título tiver um código de produto compatível, ele consulta o [GameTDB](https://www.gametdb.com/3DS/Downloads) por HTTPS. O servidor recebe o código público de quatro caracteres na URL e vê seu IP. O BrunoOS não envia a lista de títulos, os saves nem os arquivos de jogo. A opção começa desligada.

A imagem baixada fica em `/3ds/BrunoOS/covers/ABCD.jpg`, com o código do jogo no lugar de ABCD. Os arquivos existentes são preservados. As capas salvas continuam acessíveis offline. Quando falta um arquivo compatível, o estojo mostra o ícone instalado. O limite por JPEG é 256 KiB e 1024 pixels por dimensão. Para tentar de novo após falha, confira a rede e reabra o aplicativo.

### Controles

- **Esquerda / direita** percorrem o carrossel. **Cima / baixo** pulam cinco títulos. **A** abre o título selecionado.
- **L / R** trocam de categoria. Os filtros são aproximados, baseados nos nomes e identificadores dos títulos instalados. DS inclui o atalho para TWiLight Menu++ quando detectado. Nenhuma ROM solta é executada diretamente.
- **Y** abre a busca por toque. **X** marca ou desmarca o favorito. Toque na estrela para ver favoritos.
- Toque num atalho para selecionar. Toque de novo ou aperte **A** para abrir.
- **B** sai da busca ou de um filtro. Na lista principal, **B** abre a grade clássica. Volte com **B** até o carrossel.
- **Ajustes** permite trocar o tema, configurar as capas, abrir a grade ou consultar atualizações. **START** sai do aplicativo.

Preferências e favoritos do painel são gravados localmente em dois arquivos alternados na pasta `/3ds/BrunoOS/`. A instalação preserva a configuração de inicialização e o funcionamento do botão HOME.

## Se o auxiliar estiver ausente ou desatualizado

Abra o Universal-Updater e selecione a [loja BrunoOS](https://raw.githubusercontent.com/brunoserra123/BrunoOS/main/BrunoOS.unistore). Baixe **BrunoOS.3dsx**. Quando a cópia terminar, abra **BrunoOS** pelo Homebrew Launcher para atualizar um ícone anterior. Em caso de falha de conexão, anote a mensagem e o código exibido.

## Instalação

1. Guarde [BrunoOS.3dsx](./BrunoOS.3dsx) em `/3ds/BrunoOS/BrunoOS.3dsx` no SD. É o auxiliar usado para atualizar o ícone do HOME.
2. Instale [BrunoOS.cia](./BrunoOS.cia) com o FBI. Mantenha o auxiliar no cartão.
3. Abra o ícone no HOME. Use **L/R** para mudar de categoria, **A** para abrir um jogo e **START** para sair.

## Atualizações pelo console

Ao abrir, o menu consulta [version.txt](./version.txt) pelo Wi-Fi. Pressione **SELECT** para ver o resultado. Se houver uma versão mais nova, siga as opções de **A** para abrir o auxiliar, baixar o arquivo e confirmar a instalação. Mantenha o console ligado durante a gravação.

O auxiliar verifica a conexão HTTPS, o tamanho, o SHA-256, o identificador e a revisão do pacote. Só atualiza o BrunoOS já instalado no SD. A revisão atual é **8**. Se o relógio estiver incorreto, a conexão HTTPS pode falhar.

Como alternativa, abra o Universal-Updater, selecione a [loja do BrunoOS](https://raw.githubusercontent.com/brunoserra123/BrunoOS/main/BrunoOS.unistore) e escolha **BrunoOS.cia**. O Universal-Updater usa seu próprio processo de instalação.

## Versão e componentes

O pacote público mantém a inicialização do console como está. O aplicativo usa stb_image 2.34 sob a opção de domínio público para decodificar JPEG. A consulta de atualização acessa o GitHub para obter informações de versão e, sob solicitação, o instalador.

Esta compilação usa [Mbed TLS 3.6.8](./LICENSE-MbedTLS.txt) sob a licença Apache 2.0, com configuração de cliente TLS para 3DS. Os testes de menu e atualização foram feitos por simulação de serviços ARM. A operação no aparelho ainda precisa ser confirmada.
