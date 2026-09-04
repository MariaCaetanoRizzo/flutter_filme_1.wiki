# Descrição do desenvolvimento do aplicativo
Começamos a planeja-lo durante as aulas de Programação para Dispositivos Móveis, e programando a base de tudo, e só após isso, após ter consolidado a base do aplicativo, passamos tudo para a aplicação definitiva, e então começamos a adicionar mais botões ao aplicativo, a barra de scroll (rolagem) (a fonte que usamos para pegar todos os widgets, foi a própria documentação do Flutter). E então fomos "esculpindo" o aplicativo, para que ele ficasse com o designe que desejávamos. 

# Lista de Widgets utilizados
- MaterialApp
- Scaffold
- AppBar
- Container
- Center
- SizedBox
- PreferredSize
- SingleChildScrollView
- Row
- TextButton
- Text
- Column
- Stack
- ClipRRect
- Image.asset
- IconButton
- Expanded
- PageView.builder
- PageController
- TextStyle
- StatefulWidget
- State
- BoxDecoration
- IconButton
- Expanded 
- BoxShadow 
- ScrollController

## MaterialApp
O MaterialApp é o widget principal da aplicação. Ele fornece a estrutura do aplicativo e permite utilizar os componentes do Material Design. Dentro dele foi colocado o Scaffold, que funciona como uma estrutura básica para a tela, separando principalmente a barra superior, que é o AppBar, do conteúdo principal, que fica no body.

## Container
O Container é utilizado várias vezes no projeto. Ele serve para criar uma área que pode receber cor, tamanho, margem, espaçamento e decoração. Um exemplo é o fundo externo do aplicativo, que recebe uma cor cinza. Também temos um Container maior que funciona como o cartão principal do conteúdo, com fundo marrom-avermelhado, bordas arredondadas e sombra. Outro Container é utilizado sobre a capa para criar uma camada preta transparente. Isso é feito para escurecer um pouco a imagem e facilitar a visualização do logo colocado por cima.

## Center
O Center é utilizado para centralizar elementos. No começo do código, ele centraliza o aplicativo dentro do fundo cinza e, em outras partes, centraliza informações, como o contador do carrossel.

## SizedBox
O SizedBox é utilizado para definir dimensões específicas ou criar espaços entre os widgets. No código ele aparece, por exemplo, para limitar a largura do aplicativo para 450 pixels e também para criar espaços entre os títulos, imagens e seções.

## Scaffold
O Scaffold possui um AppBar, que é a barra superior do aplicativo. O AppBar recebe uma cor de fundo, centraliza o título e possui um menu na parte inferior. O título é criado usando um Text, que mostra “Querida, Encolhi as crianças”. O Text também aparece em praticamente todas as seções para mostrar títulos, nomes dos personagens, atores e outras informações.

## PreferredSize
O PreferredSize é utilizado no AppBar para definir um tamanho específico para a área inferior da barra. Nesse espaço foi colocado o menu de navegação.

## SingleChildScrollView
Dentro do PreferredSize temos um SingleChildScrollView com direção horizontal. Ele permite que o menu possa ser rolado para os lados caso os botões não caibam na largura disponível. O SingleChildScrollView também aparece no body do Scaffold. Nesse caso, ele permite que toda a página seja rolada verticalmente, já que o conteúdo possui várias seções e não cabe inteiro na tela. Dentro dele existe uma Column, que organiza todas as partes principais da página uma abaixo da outra. Nessa Column ficam a capa do filme, a seção de História, o Elenco e as Curiosidades.

## Row
O Row é utilizado para organizar widgets horizontalmente, ou seja, um ao lado do outro. Nesse código ele organiza os quatro botões do menu e também as setas junto ao carrossel do elenco. Na seção de Elenco temos outro Row, que organiza três partes: o botão de voltar, o carrossel e o botão de avançar.


## TextButton
Os TextButton são os botões utilizados no menu superior. Cada um possui um texto, como “História”, “Elenco”, “Curiosidades” e “Rapazes”. A propriedade onPressed determina o que acontece quando o usuário clica no botão. Nesse caso, cada botão chama a função _rolarParaSecao() para levar o usuário até uma parte específica da página.

## Stack
Na capa do filme é utilizado um Stack. Esse widget permite colocar vários elementos sobrepostos. Primeiro aparece a imagem da capa, depois uma camada escura transparente e, por cima, o logo do filme. Assim, os elementos ficam um sobre o outro.

## ClipRRect
O ClipRRect é utilizado para deixar as imagens com os cantos arredondados. Ele envolve o Image.asset da capa e também as imagens dos personagens.

## Image.asset
O Image.asset serve para carregar imagens que estão dentro dos arquivos do projeto Flutter. No código ele é utilizado para carregar a imagem queridacapa.png, o logo.png e as imagens dos personagens.

## Text/TextStyle
O Text aparece nos títulos das seções. Por exemplo, temos “História”, “Elenco”, “Curiosidades” e “Rapazes”. Esses textos recebem um TextStyle, que permite definir características como tamanho da fonte, cor e peso da letra. O fontWeight.bold, por exemplo, deixa o texto em negrito. O Text que mostra “1 de 8”, por exemplo, funciona como um contador para indicar qual personagem está sendo visualizado no carrossel. Esse número é atualizado através da variável _indicePersonagemAtual.

## IconButton
Os IconButton são os botões que possuem os ícones de seta. O primeiro utiliza Icons.arrow_back_ios para voltar para o personagem anterior e o segundo utiliza Icons.arrow_forward_ios para avançar para o próximo personagem. A propriedade onPressed chama as funções responsáveis pela navegação.

## Expanded 
O Expanded é utilizado para fazer o carrossel ocupar o espaço disponível entre as duas setas. Dessa forma, o PageView consegue se adaptar ao tamanho restante da tela.

## PageView.builder
O PageView.builder é o widget responsável pelo carrossel do elenco. Ele cria uma página para cada personagem usando os dados armazenados na lista _elencoDados. O itemBuilder define como cada personagem será mostrado.

## PageController
O PageController é utilizado para controlar o PageView. Ele permite mudar de personagem através das funções nextPage(), previousPage() e animateToPage(). O nextPage() passa para o próximo personagem, o previousPage() volta para o anterior e o animateToPage() pode levar diretamente para uma página específica.

## Column
Dentro de cada página do PageView existe uma Column, que organiza verticalmente a imagem do personagem, o nome e o nome do ator.

## _construirCardImagem() 
O método _construirCardImagem() cria um Container com uma decoração. Dentro dele existe um ClipRRect, que arredonda os cantos da imagem, e novamente um Image.asset, que mostra a imagem do personagem.

## BoxDecoration
O BoxDecoration é utilizado para personalizar a aparência dos Containers. Nesse projeto ele é usado principalmente para colocar cores, bordas arredondadas e sombras.

## BorderRadius.circular() 
O BorderRadius.circular() deixa os cantos dos Containers e das imagens arredondados. Quanto maior o valor utilizado, mais arredondados ficam os cantos.

## BoxShadow 
O BoxShadow cria uma sombra ao redor de determinados elementos. No código ele é utilizado no cartão principal e também nas imagens dos personagens para dar um efeito visual diferente.

## ScrollController
O ScrollController, permite controlar a rolagem do conteúdo, e o PageController, que controla o carrossel. Os dois são liberados no método dispose() para evitar que continuem ocupando memória depois que a tela deixar de ser utilizada.

# Tela Inicial
<img width="1131" height="1600" alt="WhatsApp Image 2026-09-03 at 07 20 05" src="https://github.com/user-attachments/assets/286e92fa-8553-46df-a06a-1b37f62a1d93" />
Na tela inicial do aplicativo, o usuário poderá escolher uma das seguintes opções presentes na tela: a hirtória do filme; curiosidades da criação do filme e sua longa metragem em si, como referências; o elenco do filme, vulgo atores principais, coadjuvantes, roteristas e diretor; e os créditos, de nós desenvolvedores do aplicativo e do jogo.

# História
<img width="1131" height="1600" alt="WhatsApp Image 2026-09-03 at 07 20 05 (1)" src="https://github.com/user-attachments/assets/17caad23-2d12-4f5a-a123-b1e2f6d012e8" />
Na tela de história do filme, o usuário terá total acesso ao resumo, sinopse e enredo do filme "Querida, encolhi as crianças", para que antes de jogar nossa produção, o usuário esteja situado no universo em que o jogo se passa, onde experimentos científicos são feitos sem segurança em casa.

# Curiosidades
<img width="1131" height="1600" alt="WhatsApp Image 2026-09-03 at 07 20 05 (2)" src="https://github.com/user-attachments/assets/ab3bd6dc-51ef-45d9-a4a4-549d6a7b269b" />
Na tela de curiosidades, o usuário do aplicativo, conseguirá ver tudo de inusitado do filme, como ele foi produzido, e referências presentes no longa metragem. 

# Créditos
<img width="1131" height="1600" alt="WhatsApp Image 2026-09-03 at 07 20 05 (3)" src="https://github.com/user-attachments/assets/a1ac080e-948a-4f5c-b453-2df8fe269324" />
Na tela de créditos, o usuário verá os produtores, tanto do aplicativo mobile, quanto do jogo do filme "Querida, encolhi as crianças".







