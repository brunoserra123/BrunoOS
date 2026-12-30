# BrunoOS 0.1.7

Menu de jogos e aplicativos instalados no cartão SD da família Nintendo 3DS e 2DS. Versão experimental para Luma3DS. O menu continua disponível sem Wi-Fi.

## Bateria na tela superior

A versão 0.1.7 mostra a porcentagem de bateria na biblioteca e na tela de atualizações. O sinal **+** indica carregamento. Se o console informar apenas o nível, o indicador mostra uma escala de 0 a 5. Se nenhum dos serviços responder, ele mostra **--**. A verificação de carga antes da instalação continua independente do indicador.

## Atualizar a partir da 0.1.6

1. Com o Wi-Fi conectado, pressione **SELECT** no BrunoOS ou toque em **Atualizar**. Se abriu o painel antes da publicação, pressione **A** em **Verificar novamente**.
2. Confira **v0.1.7** e pressione **A** para abrir o atualizador. A tela pode mostrar **Auxiliar 0.1.6**. Esse é o aplicativo que faz a instalação.
3. Em **Baixar a atualização**, pressione **A**. Espere o pacote ser conferido e confirme **Instalar agora** com **A**. Mantenha o console ligado até o fim da gravação.
4. Pressione **A** para abrir o BrunoOS. Confira **0.1.7 CIA** no alto da biblioteca ou **Instalado no HOME 0.1.7** em **SELECT**.

A atualização pelo BrunoOS troca o aplicativo do HOME. O auxiliar 0.1.6 pode permanecer no cartão.

## Se o auxiliar estiver ausente ou desatualizado

Abra o Universal-Updater e selecione a [loja BrunoOS](https://raw.githubusercontent.com/brunoserra123/BrunoOS/main/BrunoOS.unistore). Baixe **BrunoOS.3dsx**. Quando a cópia terminar, abra **BrunoOS** pelo Homebrew Launcher para atualizar um ícone anterior. Em caso de falha de conexão, anote a mensagem e o código exibido.

## Instalação

1. Guarde [BrunoOS.3dsx](./BrunoOS.3dsx) em `/3ds/BrunoOS/BrunoOS.3dsx` no SD. É o auxiliar usado para atualizar o ícone do HOME.
2. Instale [BrunoOS.cia](./BrunoOS.cia) com o FBI. Mantenha o auxiliar no cartão.
3. Abra o ícone no HOME. Use **L/R** para mudar de página, **A** para abrir um jogo e **START** para sair.

## Atualizações pelo console

Ao abrir, o menu consulta [version.txt](./version.txt) pelo Wi-Fi. Pressione **SELECT** para ver o resultado. Se houver uma versão mais nova, siga as opções de **A** para abrir o auxiliar, baixar o arquivo e confirmar a instalação. Mantenha o console ligado durante a gravação.

O auxiliar verifica a conexão HTTPS, o tamanho, o SHA-256, o identificador e a revisão do pacote. Só atualiza o BrunoOS já instalado no SD. A revisão atual é **7**. Se o relógio estiver incorreto, a conexão HTTPS pode falhar.

Como alternativa, abra o Universal-Updater, selecione a [loja do BrunoOS](https://raw.githubusercontent.com/brunoserra123/BrunoOS/main/BrunoOS.unistore) e escolha **BrunoOS.cia**. O Universal-Updater usa seu próprio processo de instalação.

## Versão e componentes

O pacote público mantém a inicialização do console como está. O aplicativo não envia sua lista de jogos nem seus dados salvos. A consulta acessa o GitHub para obter informações de versão e, sob solicitação, o instalador.

Esta compilação usa [Mbed TLS 3.6.8](./LICENSE-MbedTLS.txt) sob a licença Apache 2.0, com configuração de cliente TLS para 3DS. Os testes de menu e atualização foram feitos por simulação de serviços ARM. A operação no aparelho ainda precisa ser confirmada.
