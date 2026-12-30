# BrunoOS 0.1.16

O BrunoOS Games organiza jogos e aplicativos do cartão SD no Nintendo 3DS e 2DS com Luma3DS. O seletor continua manual ao ligar e o botão HOME continua pausando o jogo.

## Retorno ao Games R4

Este recurso experimental tenta abrir o Games depois que você fecha um jogo de 3DS iniciado pelo próprio Games. A revisão R4 usa a mesma chamada de reinicialização do Rosalina do Luma3DS 13.5. Se o HOME estiver ocupado durante a transição, o módulo repete as consultas por tempo limitado.

### Instalar a atualização opcional

1. Termine qualquer instalação em andamento e conecte o carregador. Abra o **BrunoOS Games** pelo ícone do HOME. Aperte **SELECT** e aguarde a consulta. Use **R** para verificar de novo, se necessário.
2. Se a Central oferecer o **Auxiliar**, atualize-o primeiro. Volte à linha **BrunoOS Games** e siga as confirmações com **A** para instalar a versão **0.1.16**.
3. Abra o **Games 0.1.16** pelo ícone do HOME e aperte **SELECT**. Quando a consulta terminar, pressione **L**. Esta etapa também funciona se a consulta à rede falhar. A opção existe somente no Games instalado pelo CIA. O atalho **Atualizações** do seletor abre o auxiliar.
4. Confira a revisão indicada em **No SD**. Para manter a atual, aperte **B**. Para instalar o **R4**, aperte **A**. Aguarde a confirmação de que o backup foi verificado e a gravação terminou. Mantenha o console ligado e o cartão inserido durante a operação.
5. Desligue completamente e ligue de novo. Abra o Rosalina com **L + ↓ + SELECT** e procure **BrunoOS R4** na linha azul. A revisão exibida ali é a que o console carregou. **B** fecha o Rosalina.

### Testar o retorno

Abra pelo Games um jogo de 3DS instalado no cartão. Aguarde dez segundos, salve a partida e aperte **HOME**. A mensagem **Software suspenso** indica que o jogo ainda está aberto. Para encerrá-lo, aperte **X** e confirme com **A**. Solte os botões e aguarde até **12 segundos** sem tocar na tela. O retorno pode fazer uma breve reinicialização. Para permanecer no HOME, segure **B** logo depois de confirmar o fechamento.

Se permanecer no HOME após uma falha ou cancelamento, abra **L + ↓ + SELECT** e confira se a opção **Voltar ao BrunoOS Games** aparece. Se estiver disponível, selecione-a e confirme com **A**. Se o retorno falhar novamente, anote a linha azul inteira antes de abrir outro programa. O teste se aplica a jogos de 3DS instalados no SD e iniciados pelo Games. Cartuchos, jogos de DS e títulos abertos diretamente pelo HOME ficam fora desse fluxo.

### Compatibilidade e recuperação

O instalador aceita modelos New com o arquivo original `/boot.firm` do Luma3DS 13.5 e um dos módulos R1, R2 ou R3 reconhecidos. O Luma precisa estar configurado para carregar módulos externos. A instalação do Games e a troca do módulo são operações separadas.

**Risco de inicialização.** Se o console não iniciar, desligue-o e renomeie `/luma/sysmodules/rosalina.cxi` para `rosalina.cxi.off` no computador. Assim o Luma usa o Rosalina interno. Para restaurar a versão anterior, copie o backup correspondente de `/3ds/BrunoOS/backups/` para `/luma/sysmodules/` com o nome `rosalina.cxi`. Os nomes dos backups começam com `Retorno-80a1e39f` para R1, `Retorno-6227dc6f` para R2 e `Retorno-416a8222` para R3. Desative o módulo externo antes de trocar a versão do Luma.

O módulo é uma modificação independente do [Rosalina do LumaTeam](https://github.com/LumaTeam/Luma3DS/tree/v13.5/sysmodules/rosalina). Consulte o [código-fonte e as instruções de compilação](./Rosalina-13.5-fonte.zip) e a [licença GPL](./LICENSE-Rosalina.txt). O SHA-256 do módulo R4 é `cbd578eb1b467edc7ac2cb37c3d8741f145b6148e7de84d2cda65652a1971ea3`. O funcionamento no console físico ainda precisa de confirmação.

## Biblioteca no Nativo 0.3

O Nativo abre na biblioteca. Desde a versão 0.1.13, o Games cria e atualiza a lista no próprio cartão quando termina de carregar os títulos. A lista em `/3ds/BrunoOS/games.bin` contém identificadores, nomes e miniaturas. Ela fica no console. O Nativo consulta a lista offline. Para iniciar uma partida, use **BrunoOS Games**, que tem acesso aos serviços de execução do 3DS.

1. Abra **BrunoOS Games** pelo ícone do HOME. Aperte **SELECT** e depois **R** para buscar as versões.
2. Atualize o **Auxiliar** se a Central pedir. Depois selecione **BrunoOS Games** e instale a 0.1.16. Confirme cada instalação com **A** quando a tela pedir.
3. Abra o Games atualizado e espere a biblioteca aparecer. Volte à Central e instale **BrunoOS Nativo 0.3**.
4. Após a confirmação, desligue o console e ligue segurando **Y**. Solte o botão quando a biblioteca abrir. Você também pode usar o seletor ao ligar.

No Nativo, use o direcional para escolher um título e **L/R** para trocar de página. **A** mostra como jogar. **X** abre as ferramentas, incluindo a calculadora. **Y** relê a lista. **SELECT** abre a ajuda de atualização. Se a lista estiver vazia ou antiga, abra o Games de novo e deixe a leitura terminar.

## Central de atualizações

No seletor manual, toque em **Atualizações** ou pressione **R**. Dentro do Games, use **SELECT** ou **Ajustes → Atualizar BrunoOS**. Para consultar o GitHub, conecte o console ao Wi-Fi e confira a data e a hora.

| Componente | Versão | O que a central atualiza |
| --- | --- | --- |
| Games | 0.1.16 | Aplicativo instalado no SD, acessível pelo HOME |
| Nativo | 0.3 | Aplicativo offline em `/luma/payloads/y_BrunoOS-Nativo.firm` |
| Seletor | Revisão 4 | Menu de escolha manual em `/boot.3dsx` |

1. Selecione um componente por toque ou com **↑ / ↓**. Confira a versão instalada e a disponível.
2. Pressione **A** para baixar. Se o Games pedir para abrir o auxiliar, confirme e siga a indicação da tela. Se houver atualização do auxiliar, faça essa etapa primeiro pelo Games.
3. Aguarde a verificação. Na tela de confirmação, **A** cria o backup e instala. **B** cancela antes de gravar. Mantenha o console ligado e o cartão inserido durante a gravação.
4. Ao terminar, aperte **A** para abrir o Games ou voltar à central. **R** consulta as versões novamente. O seletor atualizado aparece na próxima inicialização.

O Nativo recebe a atualização pela central. Ele próprio continua offline. O seletor espera sua escolha, sem contagem regressiva. O arquivo de inicialização do Luma (`boot.firm`), suas configurações e a NAND ficam fora da atualização.

### Backup e recuperação

Antes de atualizar, a central guarda a versão anterior em `/3ds/BrunoOS/backups/`. Para Games, baixa e verifica o instalador anterior do histórico deste repositório. Para Nativo, seletor e auxiliar, guarda o arquivo que estava no cartão. Jogos e saves ficam fora do backup. Se não reconhecer a versão ou não conseguir criar o backup, interrompe a operação.

Em caso de interrupção durante a gravação, pode ser necessário restaurar manualmente. Com o console desligado, preserve os arquivos do cartão e copie a versão anterior do componente para o caminho correspondente, com o nome original. Para Games, use o instalador de backup com o FBI. Se o seletor não abrir, ligue segurando **SELECT**, desative **Hbmenu autoboot** e salve com **START** para voltar ao HOME.

A central consulta [central.txt](./central.txt) e verifica HTTPS, tamanho, SHA-256 e identidade do pacote. A confiança depende da conta que publica a versão no GitHub. [version.txt](./version.txt) mantém a consulta de versões anteriores. O auxiliar é independente do ícone do HOME. Atualizações manuais por outras ferramentas seguem o procedimento próprio dessas ferramentas.

## Instalação e compatibilidade

1. Guarde [BrunoOS.3dsx](./BrunoOS.3dsx) em `/3ds/BrunoOS/BrunoOS.3dsx`. Conserve esse auxiliar no cartão.
2. Para a primeira instalação do Games, instale [BrunoOS.cia](./BrunoOS.cia) pelo FBI e abra o ícone no HOME.
3. O seletor e o Nativo são opcionais. A central atualiza instalações reconhecidas. Não substitua um arquivo de inicialização de outro aplicativo. A [loja do Universal-Updater](https://raw.githubusercontent.com/brunoserra123/BrunoOS/main/BrunoOS.unistore) oferece o Games e o auxiliar.

## Carrossel e grade com detalhes

- Na biblioteca sem filtros, pressione **B** para alternar entre **Carrossel** e **Grade**. Também é possível tocar no nome do outro visual no rodapé ou em **Ajustes → Visual da biblioteca**. O jogo selecionado se mantém na troca e o cartão guarda o visual preferido.
- Use **R** para a próxima página e **L** para a anterior. São 12 títulos por página na grade e grupos de 7 no carrossel. Na última página, **R** volta à primeira. Toque nas categorias para filtrar.
- A grade mostra 4 colunas e 3 linhas. Toque num título para selecioná-lo e toque de novo ou aperte **A** para abrir. A tela de cima mostra a capa, o nome, a categoria, o tamanho e o código quando disponíveis. A barra mostra a posição do jogo na lista.
- A capa selecionada ocupa **160 × 144 pixels** nos dois visuais. Os JPEGs desse tamanho aparecem em cores de 24 bits, sem redimensionamento.

### Envio pelo Wi-Fi e último jogo selecionado

1. Com o BrunoOS aberto, toque em **Receber** na tela inferior e aperte **A**. O receptor começa desligado. Depois da primeira ativação ele inicia toda vez que você abre o BrunoOS. **B** volta à biblioteca sem interromper o envio.
2. No celular ou computador da mesma rede, abra o endereço completo exibido no console. Digite o PIN de oito dígitos na página e escolha os arquivos CIA. Use somente uma rede privada de confiança. O endereço é local e o HTTP transmite os dados e o PIN sem criptografia. O PIN fica salvo no cartão. **Receber → X** desativa o receptor e permite gerar outro PIN na próxima ativação.
3. Acompanhe a porcentagem no ícone do BrunoOS. Os arquivos completos vão para `/cias/` sem substituir arquivos existentes. A instalação é manual pelo FBI. O receptor verifica os blocos e o formato básico. Instale apenas arquivos de origem confiável.
4. Ao abrir um jogo ou o atualizador, a transferência pausa. Mantenha a aba aberta e o celular acordado. Ao voltar ao BrunoOS com o mesmo endereço IP, a página tenta retomar a partir do último bloco confirmado. Os dados parciais ficam em `/3ds/BrunoOS/inbox/`. Não apague a pasta durante um envio.

Ao reabrir o BrunoOS, a seleção volta ao último título iniciado por ele se ainda estiver na biblioteca. Salve o progresso antes de sair do jogo. Em jogos de 3DS você pode apertar HOME e tocar no ícone do BrunoOS para trocar de aplicativo. Para DS, primeiro encerre o jogo. Sem o módulo opcional, o encerramento normal volta ao HOME.

### Biblioteca com carrossel

A tela de cima mostra o jogo selecionado e os títulos vizinhos, o tamanho quando disponível, a carga da bateria, o relógio, o sinal do Wi-Fi e o espaço usado e total do SD. A tela de toque reúne a busca, os atalhos e as categorias. A seleção pode incluir aplicativos além dos jogos. No carrossel, toque em 3DS para ver a lista completa. Na grade, use Todos para a lista completa e 3DS para o filtro de títulos dessa categoria.

### Ativar as capas

Toque em **Ajustes → Capas do GameTDB** e confirme com **A**. Depois pare em um jogo 3DS por alguns segundos. O BrunoOS primeiro tenta abrir o JPEG local. Se não existir e o título tiver um código de produto compatível, ele consulta o [GameTDB](https://www.gametdb.com/3DS/Downloads) por HTTPS. O servidor recebe o código público de quatro caracteres na URL e vê seu IP. O BrunoOS não envia a lista de títulos, os saves nem os arquivos de jogo. A opção começa desligada.

A imagem baixada fica em `/3ds/BrunoOS/covers/ABCD.jpg`, com o código do jogo no lugar de ABCD. Os arquivos existentes são preservados. As capas salvas continuam acessíveis offline. Quando falta um arquivo compatível, a biblioteca mostra o ícone instalado. O limite por JPEG é 256 KiB e 1024 pixels por dimensão. Para tentar de novo após falha, confira a rede e reabra o aplicativo.

### Controles

- **Esquerda / direita** percorrem o carrossel. Na grade, o direcional move a seleção entre os jogos. **Cima / baixo** pulam cinco títulos no carrossel. **A** abre o título selecionado.
- **L / R** mudam de página em ambos os visuais. Os filtros são aproximados, baseados nos nomes e identificadores dos títulos instalados. DS inclui o atalho para TWiLight Menu++ quando detectado. Nenhuma ROM solta é executada diretamente.
- **Y** abre a busca por toque. **X** marca ou desmarca o favorito. Toque na estrela para ver favoritos.
- Toque num atalho para selecionar. Toque de novo ou aperte **A** para abrir.
- **B** fecha a busca ou limpa a seleção de filtro ou atalho. Na lista principal, **B** muda o visual. A grade antiga continua em **Ajustes → Grade clássica**. Pressione **B** para voltar ao menu clássico e **B** de novo para sair dele.
- **Ajustes** permite trocar o tema, configurar as capas, trocar de visual, abrir a grade clássica ou consultar atualizações. **START** sai do aplicativo.

Preferências e favoritos do painel são gravados localmente em dois arquivos alternados na pasta `/3ds/BrunoOS/`. A instalação preserva a configuração de inicialização e o funcionamento do botão HOME.

## Componentes e testes

O aplicativo usa stb_image 2.34 sob a opção de domínio público para JPEG e [Mbed TLS 3.6.8](./LICENSE-MbedTLS.txt) sob a licença Apache 2.0. Os testes de atualização e navegação foram feitos com serviços simulados em ARM. A atualização pelo Wi-Fi ainda precisa ser confirmada no console.
