# BrunoOS 0.1.4

Menu de jogos e aplicativos instalados no cartão SD da família Nintendo 3DS e 2DS. Versão experimental para Luma3DS. O menu continua disponível sem Wi-Fi.

## Teste de atualização 0.1.4

Esta revisão acrescenta o botão **Atualizar** no canto superior esquerdo da tela de toque da biblioteca. Toque nele ou aperte **SELECT** para consultar a versão disponível. O download e a instalação continuam exigindo confirmação. A inicialização do console e a saída dos jogos permanecem iguais.

Quem já usa a versão 0.1.3 pode fazer o primeiro teste com **SELECT** e instalar 0.1.4 pelo Wi-Fi. O novo botão aparece após a atualização, ao reabrir o BrunoOS pelo ícone do HOME.

## Instalação

1. Guarde [BrunoOS.3dsx](./BrunoOS.3dsx) em `/3ds/BrunoOS/BrunoOS.3dsx` no SD. É o auxiliar usado para atualizar o ícone do HOME.
2. Instale [BrunoOS.cia](./BrunoOS.cia) com o FBI. Mantenha o auxiliar no cartão.
3. Abra o ícone no HOME. Use **L/R** para mudar de página, **A** para abrir um jogo e **START** para sair.

## Atualizações pelo console

Ao abrir, o menu consulta [version.txt](./version.txt) pelo Wi-Fi. Pressione **SELECT** para ver o resultado. Se houver uma versão mais nova, siga as opções de **A** para abrir o auxiliar, baixar o arquivo e confirmar a instalação. Mantenha o console ligado durante a gravação.

O auxiliar verifica a conexão HTTPS, o tamanho, o SHA-256, o identificador e a revisão do pacote. Só atualiza o BrunoOS já instalado no SD. A revisão atual é **4**. Se o relógio estiver incorreto, a conexão HTTPS pode falhar.

Como alternativa, abra o Universal-Updater, selecione a [loja do BrunoOS](https://raw.githubusercontent.com/brunoserra123/BrunoOS/main/BrunoOS.unistore) e escolha **BrunoOS.cia**. O Universal-Updater usa seu próprio processo de instalação.

## Versão e componentes

O pacote público mantém a inicialização do console como está. O aplicativo não envia sua lista de jogos nem seus dados salvos. A consulta acessa o GitHub para obter informações de versão e, sob solicitação, o instalador.

Esta compilação usa [Mbed TLS 3.6.8](./LICENSE-MbedTLS.txt) sob a licença Apache 2.0, com configuração de cliente TLS para 3DS. Os testes de menu e atualização foram feitos por simulação de serviços ARM. A operação no aparelho ainda precisa ser confirmada.
