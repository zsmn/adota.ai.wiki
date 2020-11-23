## Ferramentas usadas para o FrontEnd
* Javascript
* HTML 
* CSS
* Boostrap 4

## Hospedagem
* Primeiramente, optamos por hospedar a parte que se referem ao FrontEnd do nosso projeto por meio do Heroku devido a sua simplicidade, flexibilidade e facilidade de uso.

## Páginas da aplicação

### Página Inicial
* Como é possível perceber, tanto no site em si como em seu código, a página inicial está dividida em 3 seções:
  * Header
  * Body
  * Footer
* No Header, existem diversos botões que são utilizados para que o usuário possa navegar pelas páginas do FrontEnd. São eles: "Página Inicial", "Bichinhos", "Eventos", "Login", "Cadastro". Esses dois últimos botões citados são alterados quando o usuário está logado. O de "Login" se torna um botão de "Logout" e o botão "Cadastro" é substituído pelo userName do usuário que se encontra logado na aplicação.
* No Body, existe uma imagem inicial e uma descrição da missão da aplicação "Adota.ai". Ademais, existem declarações de usuários que já utilizaram (ou que ainda utilizam) a nossa plataforma.
* Por fim, temos no Footer alguns hyperlinks para as redes sociais do "Adota.ai": Instagram, Facebook e Twitter. Outros botões com redirecionamentos (hyperlinks) interessantes também se encontram presentes, como "Porque Adotar?", "Dicas e Cuidados", "Sobre Nós", "FAQ", "Termos de Uso".

### Página de Bichinhos
* A página possui a mesma estrutura dividida em 3 partes: Header, Body e Footer. O conteúdo das seções Header e Footer não mudam de página para página em nosso FrontEnd.
* Focando no conteúdo da seção Body, optamos por catalogar os animais disponíveis para adoção em uma estrutura dinâmica chamada de Carousel, a qual é formada por uma série da "páginas" dentro das quais estão presentes os cards individuais de cada animal disponível para a adoção. Essa estrutura foi pensada de uma forma dinâmica de modo tal que ao cadastramos um novo animal, o seu card correspondente será inserido na última página imediatamente após o último card que estava previamente cadastrado. Caso a última página disponível esteja cheia (a capacidade máxima de cada uma é de 12 cards), uma nova página será criada por meio de um código javascript e o novo card será inserido nela.
* Caso haja interesse em ver como a estrutura de Carousel foi implementada, segue abaixo um pequeno exemplo do seu uso:
```html
<div id="carouselExampleControls" class="carousel slide" data-ride="carousel">
  <div class="carousel-inner">
    <div class="carousel-item active"> <!-- carousel-item é o que foi chamado de página na descrição acima. Dentro dela é que ficam os cards dos animais -->
      <img class="d-block w-100" src="..." alt="First slide"> <!-- carousel-item é o que foi chamado de página na descrição acima. Dentro dela é que ficam os cards dos animais -->
    </div>
    <div class="carousel-item"> <!-- carousel-item é o que foi chamado de página na descrição acima. Dentro dela é que ficam os cards dos animais -->
      <img class="d-block w-100" src="..." alt="Second slide"> 
    </div>
    <div class="carousel-item"> <!-- carousel-item é o que foi chamado de página na descrição acima. Dentro dela é que ficam os cards dos animais -->
      <img class="d-block w-100" src="..." alt="Third slide">
    </div>
  </div>
  <a class="carousel-control-prev" href="#carouselExampleControls" role="button" data-slide="prev"> <!-- Botão responsável pela locomoção entre as páginas do Carousel -->
    <span class="carousel-control-prev-icon" aria-hidden="true"></span>
    <span class="sr-only">Previous</span>
  </a>
  <a class="carousel-control-next" href="#carouselExampleControls" role="button" data-slide="next"> <!-- Botão responsável pela locomoção entre as páginas do Carousel -->
    <span class="carousel-control-next-icon" aria-hidden="true"></span> 
    <span class="sr-only">Next</span>
  </a>
</div>
```


### Página de Eventos

### Página de Login

### Página de Cadastro

### Página de Cadastro de Animais

### Página de Cadastro de Eventos



