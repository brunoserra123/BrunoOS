# BrunoOS 0.1.6

Menu de jogos e aplicativos instalados no cartão SD da família Nintendo 3DS e 2DS. Versão experimental para Luma3DS. O menu continua disponível sem Wi-Fi.

## Correção de conexão e teste da atualização pelo Wi-Fi

A versão 0.1.6 evita descartar uma conexão pronta quando o [3DS ainda indica uma operação em andamento](https://github.com/devkitPro/libctru/issues/412). Em caso de falha de conexão, a tela pode exibir um código para diagnóstico. O aplicativo usa o serviço de nomes do próprio console, tenta outros endereços IPv4 do GitHub se a conexão falhar e separa os erros de rede, HTTP e TLS. Mantém o botão **Atualizar** no topo da tela de toque e o atalho **SELECT**. A inicialização e a saída dos jogos permanecem iguais.

Se a versão anterior mostrar “GitHub indisponível” ou “Rede: conexão com o GitHub falhou”, use o Universal-Updater para obter o novo auxiliar, mesmo que a consulta no BrunoOS falhe.

1. Pressione **X** no painel de atualizações ou abra o Universal-Updater no HOME. Se necessário, adicione a [loja BrunoOS](https://raw.githubusercontent.com/brunoserra123/BrunoOS/main/BrunoOS.unistore) no seletor de lojas. Confira se a ficha mostra **0.1.6**.
2. Para testar o atualizador do BrunoOS, escolha **BrunoOS.3dsx**. Quando a cópia terminar, abra o BrunoOS pelo **Homebrew Launcher**. Confira a identificação **Auxiliar 0.1.6** na tela superior. O auxiliar abre a consulta automaticamente quando o ícone do HOME é mais antigo.
3. Quando aparecer a versão, pressione **A** para baixar. Aguarde a conferência do pacote e confirme em **A**. Deixe o aparelho ligado até concluir.
4. Como alternativa, a opção **BrunoOS.cia** no Universal-Updater instala diretamente o ícone do HOME. O aplicativo e o auxiliar são arquivos separados.

## Instalação

1. Guarde [BrunoOS.3dsx](./BrunoOS.3dsx) em `/3ds/BrunoOS/BrunoOS.3dsx` no SD. É o auxiliar usado para atualizar o ícone do HOME.
2. Instale [BrunoOS.cia](./BrunoOS.cia) com o FBI. Mantenha o auxiliar no cartão.
3. Abra o ícone no HOME. Use **L/R** para mudar de página, **A** para abrir um jogo e **START** para sair.

## Atualizações pelo console

Ao abrir, o menu consulta [version.txt](./version.txt) pelo Wi-Fi. Pressione **SELECT** para ver o resultado. Se houver uma versão mais nova, siga as opções de **A** para abrir o auxiliar, baixar o arquivo e confirmar a instalação. Mantenha o console ligado durante a gravação.

O auxiliar verifica a conexão HTTPS, o tamanho, o SHA-256, o identificador e a revisão do pacote. Só atualiza o BrunoOS já instalado no SD. A revisão atual é **6**. Se o relógio estiver incorreto, a conexão HTTPS pode falhar.

Como alternativa, abra o Universal-Updater, selecione a [loja do BrunoOS](https://raw.githubusercontent.com/brunoserra123/BrunoOS/main/BrunoOS.unistore) e escolha **BrunoOS.cia**. O Universal-Updater usa seu próprio processo de instalação.

## Versão e componentes

O pacote público mantém a inicialização do console como está. O aplicativo não envia sua lista de jogos nem seus dados salvos. A consulta acessa o GitHub para obter informações de versão e, sob solicitação, o instalador.

Esta compilação usa [Mbed TLS 3.6.8](./LICENSE-MbedTLS.txt) sob a licença Apache 2.0, com configuração de cliente TLS para 3DS. Os testes de menu e atualização foram feitos por simulação de serviços ARM. A operação no aparelho ainda precisa ser confirmada.
