A interface do usuário consiste em quatro guias, que são

* [Importar](https://github.com/CarVac/filmulator-gui/wiki/Pt%3A-Guia-básico-da-Interface#Importar)
* [Organizar](https://github.com/CarVac/filmulator-gui/wiki/Basic-guide-to-the-User-Interface#Organizar)
* [Filmulator](https://github.com/CarVac/filmulator-gui/wiki/Basic-guide-to-the-User-Interface#Filmulator)
* [Configurações](https://github.com/CarVac/filmulator-gui/wiki/Pt%3A-Guia-básico-da-Interface#Configurações)

Eles controlam o módulos do Filmulator. Você pode alternar entre eles a qualquer momento sem perder o trabalho.

Na parte inferior, em todos os módulos, está a [Fila](https://github.com/CarVac/filmulator-gui/wiki/Pt%3A-Guia-básico-da-Interface#Fila). A fila mostra as imagens que você deseja processar.

A maioria dos botões e ferramentas tem dicas completas que fornecem informações úteis quando você passa o mouse sobre os nomes; se você se esquecer de algo, leia esta referência rápida. 

# Importar
![Import overview](https://i.imgur.com/bWT4dsg.png)

A aba Importar possui uma lista de controles deslizantes e caixas de entrada de texto à esquerda e alguns botões com perfis de importação à direita.

Se alguma dos perfis se adequar ao seu caso de uso, pressione o botão correspondente e ele configurará o Filmulator para importar da maneira que você precisa. 

![Import tool list](https://i.imgur.com/MilNhUg.png)

A maioria dessas configurações são memorizadas para que, ao fechar o programa e reabri-lo, você esteja no mesmo lugar. Uma exceção é o diretório ou arquivo de origem, que você deve escolher a cada vez, e os dois conjuntos de botões de opção que, por padrão, são importar de um diretório e importar no local.

Normalmente, você pode fechar o programa a qualquer momento sem problemas. Se você estiver importando no momento, nada de ruim acontecerá, mas você terá que reiniciar a importação. Tudo o que já foi importado será ignorado.

O controle deslizante Compensação UTC da câmera informa ao programa para qual fuso horário a câmera está definida, e será usado em todas as sessões de edição para que você não precise alterá-lo, a menos que realmente o altere em sua(s) câmera(s).

O conjunto de botões da opção Import Directory/Import Files permite que você escolha importar todos os arquivos RAW contidos em um diretório ou apenas um (ou vários) arquivos.

A caixa de entrada de texto Diretório de origem, visível quando Importar diretório é selecionado, permite escolher um diretório do qual importar. Digite-o ou clique no botão Selecionar um diretório para usar uma caixa de diálogo gráfica. Ele pesquisará recursivamente em todos os subdiretórios por fotos RAW. Caso apareça um triângulo de advertência, passe o mouse sobre a caixa de texto e uma dica explicará o que precisa ser feito para solucionar o problema.

A caixa de entrada de texto Arquivos de origem, visível quando Importar arquivos é selecionado, permite escolher um ou mais arquivos dos quais importar. Você pode inserir uma lista separada por vírgulas de caminhos de arquivo absolutos, ou pode apenas clicar no botão Selecionar Arquivos para usar uma caixa de diálogo gráfica. Caso apareça um triângulo de advertência, passe o mouse sobre a caixa de texto e uma dica explicará o que precisa ser feito para solucionar o problema.

O conjunto de botões da opção Copiar para diretório/Importar no local permite que você opte por copiar todos os arquivos em uma estrutura de arquivos organizada ou simplesmente deixá-los onde estão. Ao escolher importar no local, todas as configurações irrelevantes são ocultadas.

O controle deslizante Compensação Local UTC, visível quando Copiar para diretório é selecionado, informa ao programa em que fuso horário as fotos foram tiradas. Isso não se refere à configuração de fuso horário do computador que você está usando. Isso afeta apenas as pastas do sistema de arquivos de ano/mês/dia em que as imagens são classificadas, caso você esteja acessando as fotos usando um navegador de arquivos normal fora do Filmulator.

A caixa de entrada de texto Diretório de destino, visível quando Copiar para diretório é selecionado, define a pasta em que as fotos importadas irão. Por exemplo, você pode querer defini-la como seu diretório de Fotos, ou uma subpasta se desejar ter o raiz do seu diretório de fotos limpo. Se o diretório raiz não existir (digamos, se você o digitou), ele será criado. Se você vir um triângulo de advertência, passe o mouse sobre a caixa de texto e uma dica explicará o que precisa ser feito para solucionar o problema.

A caixa de entrada de texto opcional Backup Directory, visível quando Copiar para o diretório é selecionado, define um destino opcional para um backup simultâneo de seus arquivos brutos quando você importa. Se não existir (por exemplo, se for um disco rígido externo que não está conectado), não será criado e os arquivos não serão copiados.

A caixa de entrada de texto Estrutura do diretório, visível quando Copiar para o diretório é selecionado, define a estrutura do diretório dos arquivos. Isso tem uma flexibilidade considerável. Você pode usar descritores de string de data e hora (conforme mostrado na tabela abaixo), desde que estejam separados por pontuação, e também pode usar palavras e frases entre 'aspas simples'. Se você espera importar um grande número de arquivos em relativamente poucos diretórios, como as fotos de férias inteiras em uma pasta dedicada, sugere-se habilitar a opção Anexar identificador exclusivo.


| Expression | Output 
| ---------- | ------ |
| d | the day as a number without a leading zero (1 to 31) |
| dd | the day as a number with a leading zero (01 to 31) |
| ddd | the abbreviated localized day name ('Mon' to 'Sun') |
| dddd | the long localized day name ('Monday' to 'Sunday') |
| M | the month as a number without a leading zero (1 to 12) |
| MM | the month as a number with a leading zero (01 to 12) |
| MMM | the abbreviated localized month name ('Jan' to 'Dec') |
| MMMM | the long localized month name ('January to 'December') |
| yy | the year as a two-digit number (00 to 99) |
| yyyy | the year as a four digit number |
| h | the hour without a leading zero (0 to 23 or 1 to 12 if AM/PM display) |
| hh | the hour with a leading zero (00 to 23 or 01 to 12 if AM/PM display) |
| H | the hour without a leading zero (0 to 23, even if AM/PM display) |
| HH | the hour with a leading zero (00 to 23, even if AM/PM display) |
| m | the minute without a leading zero (0 to 59) |
| mm | the minute with a leading zero (00 to 59) |
| s | the second without a leading zero (0 to 59) |
| ss | the second with a leading zero (00 to 59) |
| AP or A | use AM/PM display. *AP* or *A* will be replaced by either 'AM' or 'PM'. |
| ap or a | use am/pm display. *ap* or *a* will be replaced by either 'am' or 'pm'. |

A opção Anexar identificador exclusivo, visível quando Copiar para o diretório é selecionado, permite acrescentar uma sequencia única de algarismos ao final do nome do arquivo. Isso é útil ao tirar muitas fotos por dia com várias câmeras da mesma marca; caso contrário, você pode obter conflitos de nome de arquivo.

A opção Atualizar locais de arquivo, visível quando Importar no local é selecionado, percorrerá os arquivos selecionados e atualizará seus locais conforme registrados no banco de dados, se já existirem. Isso é útil para gerenciar backups: use rsync periodicamente para copiar seu diretório principal de fotos (e imagens exportadas!) para um disco rígido externo e, em seguida, importe no local com locais de arquivos atualizados. Depois de fazer isso, você pode excluir as fotos do diretório principal de processamento. Basta reconectar o seu HD externo se quiser ter acesso às fotos no Filmulator.

A opção Enfileirar fotos importadas permite que você escolha se deseja ou não enfileirar cada foto à medida que ela é importada, ou esperar até mais tarde para enfileirá-las. Se você deseja processar apenas alguns de um lote de importação grande, desative essa opção. Ao atualizar os locais dos arquivos em massa (consulte o parágrafo anterior), é sugerido que você desligue isso.

Importar. Pressione este botão para iniciar a importação. Pressioná-lo uma segunda vez causa pouco dano; ele examinará rapidamente o mesmo diretório de origem uma segunda vez, mas não processará as fotos uma segunda vez.
A barra de progresso. Passe o mouse sobre ele para ver uma versão numérica de seu progresso.

A mecânica de importação é descrita aqui:

Se um arquivo com o mesmo nome já existir no mesmo local do backup, o novo não o substituirá.
Se não houver um arquivo com o mesmo nome no mesmo local do backup, o arquivo será copiado.
Se o arquivo tiver uma correspondência exata no banco de dados, a nova versão será copiada para o destino principal, esteja ou não lá.
Se o arquivo não tiver uma correspondência exata no banco de dados, ele será processado para gerar uma miniatura, copiado para o diretório de destino e inserido no banco de dados.

Se atualizar os locais dos arquivos:

Se um arquivo compartilhar o mesmo conteúdo de um que já existe no banco de dados, o banco de dados mudará a entrada dessa foto para apontar para o arquivo recém-importado.
Se o arquivo não tiver o mesmo conteúdo de um que já existe no banco de dados, ele será ignorado.


# Organizar

A guia Organizar apresenta um painel à esquerda para filtrar e organizar, um histograma na parte superior mostrando quantas fotos você tirou em cada dia e uma exibição mostrando as imagens que você filtrou.

Painel esquerdo

Fuso horário

O controle deslizante de fuso horário controla quando meia-noite é para dividir as fotos entre dias diferentes.
Classificação mínima e máxima

Esses controles deslizantes permitem ocultar quaisquer imagens com uma classificação abaixo e acima dos valores selecionados.
Enfileirar tudo

Este botão permite colocar instantaneamente todas as imagens atualmente no intervalo de datas que atendem aos critérios de classificação na fila.
Histograma de data

Cada dia tem seu próprio bar. A altura da barra é proporcional ao logaritmo do número de imagens tiradas naquele dia. Só vai sair do topo se você importar todos os quadros de um dia inteiro de filmagens de velocidade extremamente alta, e a taxa de importação de forma realista é a limitação aí.

Arraste para a esquerda e para a direita para rolar, passe o mouse para ver qual é a data exata e clique duas vezes para selecionar um dia específico. Se desejar ver fotos de um intervalo de datas, clique duas vezes em uma das extremidades do intervalo desejado e, a seguir, clique com o botão direito ou clique com a tecla Shift na outra extremidade do intervalo. Isso mostrará imagens de todos os dias selecionados. Se você clicar com o botão direito ou clicar com a tecla Shift novamente, ele selecionará um novo intervalo com base na última data em que você clicou duas vezes.

Você também pode navegar pelo histograma de data usando as teclas de seta. Quando estiver na guia Organizar, as setas para a esquerda e para a direita alternarão o dia selecionado, e segurar a tecla shift enquanto faz isso permitirá que você selecione um intervalo de datas.

Se desejar cancelar a seleção do intervalo de datas, clique duas vezes em uma nova data ou selecione um dia no calendário no painel esquerdo.
A visão organizada

Mostra as imagens do dia atual que atendem aos requisitos de classificação atuais.

Passe o mouse sobre uma foto para ver seu nome de arquivo e data de captura. Clique nele para selecioná-lo, o que permite editar sua classificação clicando próximo à borda superior. (Mais recursos por vir.) Clique mais uma vez (não em nenhum dos controles) para desmarcar a imagem.

Clique duas vezes em uma foto para colocá-la na fila.

As fotos que tiveram as configurações alteradas em relação às iniciais terão um fundo verde escuro em vez de cinza.
Fila

Agora é um bom momento para discutir a fila.

A fila está na parte inferior da tela em todos os modos. Você pode arrastá-lo para alterar seu tamanho de muito pequeno para muito grande; as imagens são dimensionadas para caber.

O conteúdo da fila, como a maioria dos controles deslizantes, permanece se você fechar o programa e reabri-lo. Uma exceção é que, enquanto o Filmulator está em alfa, pode haver mudanças no banco de dados grandes o suficiente para garantir a limpeza completa da fila na primeira inicialização após uma atualização.

As fotos são mostradas lado a lado na fila. As fotos enfileiradas mais recentemente são adicionadas ao lado direito. Você pode arrastar as imagens para a esquerda e direita para rolar ou usar a roda do mouse (ou rolagem com dois dedos). Abaixo de cada foto há uma barra de status. Se a barra estiver laranja, a foto foi editada. Se estiver em branco, nenhuma configuração foi alterada do padrão. Se a barra estiver verde, a foto foi gravada em JPEG ou TIFF. Se apenas o terço central da barra estiver verde, a foto foi selecionada para exportação, mas ainda não foi salva (ainda não foi implementada).

Para ativar uma imagem para operar, clique duas vezes nela. Isso não é mantido nas sessões; se você reiniciar o programa, terá que encontrar a imagem na qual estava trabalhando. A imagem selecionada terá uma barra laranja no topo de sua entrada na fila.

Você pode clicar com o botão direito em uma foto para acessar várias operações em um menu de contexto.
Esquecer fotos fará com que o Filmulator esqueça todas as fotos marcadas com um X e que estão atualmente na fila. Isso não excluirá nenhum arquivo, mas esquecerá os parâmetros de processamento usados ​​para esses arquivos.
Limpar toda a fila remove todas as imagens da fila. Para evitar a ativação acidental, ele possui um bloqueio temporizado. Para operá-lo, pressione o botão uma vez, aguarde 3 segundos, até que "... aguarde um momento ..." desapareça, a seguir clique no botão enquanto diz "Tem certeza?". Se você clicar mais cedo enquanto o botão diz "... Espere um momento ...", ele retorna ao estado inicial bloqueado. Da mesma forma, se você esperar muito tempo após a mensagem "Tem certeza?" o texto for exibido, ele também voltará ao estado inicial.
Remover da fila simplesmente remove aquela foto da fila.
Copiar todas as configurações permite copiar todas as configurações de processamento da imagem selecionada. A cópia parcial ainda não foi implementada ...
As configurações de colagem, desabilitadas por padrão, permitem colar todas as configurações copiadas em uma imagem selecionada. Você pode fazer isso várias vezes sem precisar copiar várias vezes, mas depois de alternar a foto ativa ou mover um controle deslizante na guia Filmulate, ela 'esquecerá' e você terá que copiar novamente.
A linha inferior de botões X e 0 a 5 permite que você dê uma classificação à foto selecionada (que é transferida para a guia Organizar). A classificação atual está desabilitada. Se você definir a classificação como X, isso torna a imagem elegível para esquecimento, desde que permaneça na fila.

Quando na guia Filmulate, você pode alternar entre as imagens ativas pressionando para a direita ou para a esquerda. Você também pode ajustar a classificação da imagem atual pressionando para cima ou para baixo ou, alternativamente, pressionando X ou 0 a 5 para definir diretamente a classificação.

# Filmulator

A guia Filmulate é onde você realmente edita as fotos. Isso fornecerá apenas uma breve visão geral da interface; outro artigo descreve a melhor forma de processar fotos.
Painel de ferramentas

O lado direito apresenta um painel com um histograma e os controles para vários parâmetros de processamento. No topo está um histograma dos valores de brilho da imagem atual. Abaixo está uma lista de ferramentas de processamento, com um par de pequenos histogramas fornecendo informações de brilho em vários estágios do pipeline de processamento. As ferramentas e pequenos histogramas estão precisamente na ordem em que são aplicados à foto de cima para baixo.

Na parte inferior estão os botões "Salvar TIFF" e "Salvar JPEG". Isso salvará um TIFF descompactado de 16 bits e JPEG de 8 bits, respectivamente, no mesmo diretório em que o arquivo bruto está. Ele será denominado [nome da imagem] -output. [Extensão].
Sliders

Slider 

A maioria das ferramentas é operada por controles deslizantes. Você pode clicar na alça cinza e arrastar para ajustar o valor ou simplesmente clicar com o botão esquerdo do mouse na barra laranja e a alça pulará para o local do mouse.

Para redefinir o controle deslizante para seu valor padrão, você pode clicar duas vezes com o botão direito em qualquer lugar na alça ou barra do controle deslizante ou pode clicar no botão [].

Se a barra deslizante laranja tiver pontos pretos, ela se ajustará a esses valores discretos.

Qualquer outro controle deslizante pode ser ajustado continuamente. Se desejar precisão adicional no ajuste, clique com o botão direito no nome da ferramenta para revelar ou ocultar um mostrador circular. Arraste em qualquer lugar começando no círculo (incluindo o pequeno círculo interno) para ajustar o controle deslizante. Arrastar no sentido horário moverá o controle deslizante para a direita, enquanto arrastar no sentido anti-horário moverá o controle deslizante para a esquerda. Oito rotações completas do círculo são equivalentes à amplitude total do movimento do controle deslizante. Você pode arrastar com o cursor do mouse para fora do círculo; isso pode resultar em extrema precisão de ajustes.
Barra de informações e navegação

No topo da parte principal da janela está, da esquerda para a direita, uma barra de progresso para o processamento atual, algumas informações sobre a foto atualmente ativa, em seguida, botões para alterar o brilho do fundo, amostragem do balanço de branco, corte e rotação da imagem e nivelamento.
Janela de visualização da imagem

Na parte principal da janela está a janela de exibição de imagem. A imagem é sempre mostrada em escala a partir da resolução total, permitindo que você faça zoom e panorâmica livremente sem esperar e fornecendo uma visão precisa de quão ruidosa é a imagem. Quando você altera um parâmetro de processamento, por padrão, ele renderiza rapidamente uma visualização de baixa resolução para maior capacidade de resposta antes de trabalhar na imagem inteira.

Quando uma imagem é selecionada pela primeira vez, uma visualização em miniatura é fornecida para feedback imediato. Assim que a imagem for processada, ela será exibida em resolução total.

Para navegar, clique e arraste o mouse. A imagem tem algum 'impulso', então, mesmo depois de mexer, ela desliza suavemente até parar. Se quiser pará-lo antes, basta clicar novamente para 'agarrar' e soltar sem mover o mouse.

O zoom pode ser executado de duas maneiras: clicando duas vezes e rolando. A rolagem ampliará livremente a imagem sobre o cursor do mouse; você pode aumentar o zoom até que tudo que você possa ver seja um pixel, e você pode diminuir o zoom até que a imagem inteira seja menor do que um pixel. Um clique duplo ajustará a ampliação para caber na tela ou 1: 1, útil se você aumentar ou diminuir o zoom muito.

A rolagem sempre amplia o cursor do mouse. Se você aumentar o zoom fora da imagem, simplesmente arraste um pouco e ela se encaixará na borda mais próxima da imagem.
Rolar para fora amplia o cursor do mouse, exceto se alguma borda estiver visível após o zoom, ele se ajusta à borda mais próxima. Se a imagem for menor do que a janela de exibição, ela irá recentralizar a imagem.
    Clicar duas vezes quando a imagem for menor do que a tela retornará a imagem para caber na tela.
    Clicar duas vezes quando a imagem se ajusta à tela fará o zoom de 1: 1 sobre o mouse.
    Clicar duas vezes quando a imagem é maior do que a tela, mas menor que 1: 1, aumentará o zoom de 1: 1 sobre o mouse.
    Clicar duas vezes quando a imagem é 1: 1 irá retornar para caber na tela.
    Clicar duas vezes quando a imagem for maior que 1: 1 retornará a 1: 1 sobre o mouse.

# Configurações

Escala da interface do usuário: quão grande em relação ao padrão para tornar a interface do usuário. Para uma tela de alto DPI ('retina'), um valor de 1,2 a 2,0 é típico, dependendo de quão bons são seus olhos e quão densa é exatamente a tela. Isso redimensiona todos os aspectos do programa, exceto para a escala 1: 1, que permanece em 1 pixel de imagem para um pixel de dispositivo. O botão de redefinir nesta ferramenta define de volta para o valor de escala da IU da última vez que as configurações foram salvas.
    Usar idioma do sistema: desligar essa opção definirá o idioma da interface do usuário do Filmulator para inglês, em vez de qualquer idioma para o qual seu computador esteja configurado.
    Imagem do editor suave: se deve ou não mapear a visualização do editor quando o zoom for menor que 1: 1. Para imagens ruidosas e objetos finos como fios no céu, desligar isso pode resultar em padrões ondulados ou outros artefatos. No entanto, ativá-lo afeta negativamente a nitidez da visualização, portanto, você pode preferir deixá-lo desativado, especialmente em telas de baixa resolução.
    Reduza o uso de memória: Não mantenha os resultados computacionais intermediários na imagem em tamanho real. Isso reduz drasticamente a capacidade de resposta ao não renderizar uma pequena visualização, mas também reduz drasticamente o consumo de memória de estado estável ao trabalhar em imagens grandes.
    Renderize primeiro uma pequena visualização: para fazer a visualização responder mais rapidamente ao movimento do controle deslizante, renderize e exiba uma visualização de baixa resolução antes de continuar a trabalhar na visualização de resolução total. O padrão é ativado; desative-o principalmente se estiver ficando sem memória, mesmo depois de ativar Reduzir o uso de memória.
    Resolução de renderização da visualização: Você pode selecionar o tamanho da visualização rápida que deseja. Resoluções menores irão loomais suaves, mas os controles deslizantes responderão mais rapidamente e o uso de RAM será reduzido, enquanto as resoluções mais altas parecem mais nítidas, mas reduzem a capacidade de resposta. O padrão é 1.500 pixels no lado longo. A visualização em resolução total ainda é calculada posteriormente, independentemente desta configuração.

Pressionar o botão Salvar configurações registrará as alterações. Escala da interface do usuário, Reduz o uso de memória, Renderiza uma pequena visualização primeiro e A resolução de renderização da visualização não muda até que o programa seja reiniciado, mas a suavização da imagem do editor será aplicada imediatamente.

Na segunda coluna da guia Configurações, você encontrará ferramentas relacionadas a bancos de dados secundários de informações de lentes e câmeras.

Os dois primeiros estão relacionados ao Lensfun, o banco de dados de correções de lentes.

Verificar se há atualizações de correção de lente permite que você descubra se há novas correções de lente disponíveis.
Atualizar banco de dados de correção de lentes fará o download do banco de dados mais recente para o seu computador. Reinicie o Filmulator após fazer isso para aproveitar as vantagens das novas informações de correção de lente.

O terceiro é para constantes de câmera que, por enquanto, principalmente melhoram o manuseio de destaques brilhantes para certas câmeras. Se você notar realces cortados em roxo, tente baixar as últimas constantes da câmera para corrigir isso.