# BrunoOS 0.1.15

Biblioteca de jogos e aplicativos do cartão SD para Nintendo 3DS e 2DS com Luma3DS. O menu funciona offline. Esta é uma versão experimental.

## Retorno ao Games R3 · opcional e experimental

O **Games 0.1.15** traz uma revisão do módulo de retorno para o **Luma3DS 13.5**. O seletor continua manual ao ligar. Atualizar o Games pelo Wi-Fi apenas disponibiliza o módulo. Para trocar o Rosalina do cartão, é preciso confirmar a operação à parte.

1. Espere terminar qualquer instalação em andamento e conecte o carregador. Abra o **BrunoOS Games** pelo ícone no HOME. Aperte **SELECT**, aguarde a consulta e use **R** para verificar de novo se necessário.
2. Se a Central oferecer o **Auxiliar**, atualize-o primeiro. Volte à linha **BrunoOS Games** e siga as confirmações com **A** para instalar o Games 0.1.15. Aguarde a mensagem de conclusão.
3. Volte ao **Games 0.1.15**. Aperte **SELECT**, aguarde a consulta e pressione **L** na Central. A opção **Retorno ao Games R3** só aparece na versão do Games instalada pelo CIA. Como o módulo já vem dentro do aplicativo, essa etapa também funciona depois de uma falha de rede.
4. Leia o aviso. **B** cancela. **A** cria e confere o backup, instala o módulo no SD e verifica o resultado. Não desligue durante a gravação. Depois da confirmação de sucesso, **desligue totalmente e ligue de novo** para carregar a versão nova.

### Como testar

Escolha **BrunoOS Games** e abra um jogo de 3DS instalado no cartão. Espere pelo menos dez segundos e salve a partida. **HOME** continua pausando. Para encerrar, aperte **X** e confirme com **A**. Solte os botões e aguarde **12 segundos** sem tocar na tela nem abrir o Rosalina. O comportamento esperado é uma breve reinicialização para voltar ao Games. Para permanecer no HOME dessa vez, segure **B** logo após confirmar o fechamento.

O teste não abrange cartuchos, jogos de DS nem jogos abertos diretamente pelo HOME. O R2 podia mostrar “HOME ocupado” na primeira resposta diferente da esperada. O R3 aguarda a transição por tempo limitado. Exige duas leituras seguidas do HOME livre e confere o estado mais uma vez antes da reinicialização. Se houver outro aplicativo ativo ou o fechamento não puder ser confirmado, ele interrompe o retorno. Se ficar no HOME, sem abrir outro aplicativo, pressione **L + ↓ + SELECT** e confira a linha azul do BrunoOS. A linha começa com **BrunoOS R3**. Se a tela ativa não for confirmada, anote a linha inteira com os códigos de menu (H), tela ativa (A), aplicativo (S) e posição (P). Os códigos ficam apenas na memória do aparelho. **B** fecha o Rosalina.

### Compatibilidade e recuperação

A instalação opcional só aceita modelos New, o arquivo original `/boot.firm` do Luma3DS 13.5 e uma das duas versões anteriores reconhecidas do retorno do BrunoOS (R1 ou R2). O instalador verifica os arquivos por SHA-256. O destino é `/luma/sysmodules/rosalina.cxi`. O módulo precisa do carregamento de módulos externos já habilitado no Luma. O instalador não altera essa configuração.

**Risco de inicialização.** Se houver falha ao ligar, desligue completamente o console. No computador, renomeie `/luma/sysmodules/rosalina.cxi` para `rosalina.cxi.off` para voltar ao Rosalina interno do Luma. Para restaurar a versão anterior do retorno, copie o arquivo correspondente de `/3ds/BrunoOS/backups/` para a pasta `/luma/sysmodules/` com o nome `rosalina.cxi`. O backup do R2 começa com `Retorno-6227dc6f` e o do R1 com `Retorno-80a1e39f`. Desative o módulo externo antes de trocar de versão do Luma.

O módulo independente é uma modificação do [Rosalina do LumaTeam](https://github.com/LumaTeam/Luma3DS/tree/v13.5/sysmodules/rosalina). Consulte o [código-fonte correspondente e as instruções de compilação](./Rosalina-13.5-fonte.zip) e a [licença GPL](./LICENSE-Rosalina.txt). O SHA-256 do módulo R3 é `416a82229c940aae0cd0add7a4f4b9a7a4dfd998fefce5dfd5a2cfcfa24bf831`. Os testes desta revisão usaram serviços simulados em ARM. O retorno ainda precisa ser validado no console físico.

## Biblioteca no Nativo 0.3

O Nativo abre na biblioteca. Desde a versão 0.1.13, o Games cria e atualiza a lista no próprio cartão quando termina de carregar os títulos. A lista em `/3ds/BrunoOS/games.bin` contém identificadores, nomes e miniaturas. Ela fica no console. O Nativo consulta a lista offline. Para iniciar uma partida, use **BrunoOS Games**, que tem acesso aos serviços de execução do 3DS.

1. Abra **BrunoOS Games** pelo ícone do HOME. Aperte **SELECT** e depois **R** para buscar as versões.
2. Atualize o **Auxiliar** se a Central pedir. Depois selecione **BrunoOS Games** e instale a 0.1.15. Confirme cada instalação com **A** quando a tela pedir.
3. Abra o Games atualizado e espere a biblioteca aparecer. Volte à Central e instale **BrunoOS Nativo 0.3**.
4. Após a confirmação, desligue o console e ligue segurando **Y**. Solte o botão quando a biblioteca abrir. Você também pode usar o seletor ao ligar.

No Nativo, use o direcional para escolher um título e **L/R** para trocar de página. **A** mostra como jogar. **X** abre as ferramentas, incluindo a calculadora. **Y** relê a lista. **SELECT** abre a ajuda de atualização. Se a lista estiver vazia ou antiga, abra o Games de novo e deixe a leitura terminar.

## Central de atualizações

No seletor manual, toque em **Atualizações** ou pressione **R**. Dentro do Games, use **SELECT** ou **Ajustes → Atualizar BrunoOS**. Para consultar o GitHub, conecte o console ao Wi-Fi e confira a data e a hora.

| Componente | Versão | O que a central atualiza |
| --- | --- | --- |
| Games | 0.1.15 | Aplicativo instalado no SD, acessível pelo HOME |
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

Ao reabrir o BrunoOS, a seleção volta ao último título iniciado por ele se ainda estiver na biblioteca. Salve o progresso antes de sair do jogo. Em jogos de 3DS você pode apertar HOME e tocar no ícone do BrunoOS para trocar de aplicativo. Para DS, primeiro encerre o jogo. O encerramento normal continua voltando ao HOME.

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
