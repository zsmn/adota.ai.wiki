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
* Focando no conteúdo da seção Body, temos nela um botão de cadastro de animais, que quando é pressionado encaminha o usuário para a página de cadastro de animais para a adoção.
* Além disso, nessa mesma seção Body, optamos por catalogar os animais disponíveis para adoção em uma estrutura dinâmica chamada de Carousel, a qual é formada por uma série da "páginas" dentro das quais estão presentes os cards individuais de cada animal disponível para a adoção. Essa estrutura foi pensada de uma forma dinâmica de modo tal que ao cadastramos um novo animal, o seu card correspondente será inserido na última página imediatamente após o último card que estava previamente cadastrado. Caso a última página disponível esteja cheia (a capacidade máxima de cada uma é de 12 cards), uma nova página será criada por meio de um código javascript e o novo card será inserido nela.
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
* A página possui a mesma estrutura dividida em 3 partes: Header, Body e Footer. O conteúdo das seções Header e Footer não mudam de página para página em nosso FrontEnd.
* Focando no conteúdo da seção Body, temos nela um botão de cadastro de eventos, que quando é pressionado encaminha o usuário para a página de cadastro de eventos futuros voltados para adoção.
* Ademais, nessa mesma seção, optamos por catalogar os eventos disponíveis na mesma estrutura de Carousel já citada, a qual é formada por uma série da "páginas" dentro das quais estão presentes os cards individuais evento. Essa estrutura foi pensada de uma forma dinâmica de modo tal que ao cadastramos um novo evento, o seu card correspondente será inserido na última página imediatamente após o último card que estava previamente cadastrado. Caso a última página disponível esteja cheia (a capacidade máxima de cada uma é de 3 cards), uma nova página será criada por meio de um código javascript e o novo card, correspondente ao novo evento cadastrado, será inserido nela.
* A estrutura do Carousel é muita parecida com a que foi descrita na página de Bichinhos. Maiores detalhes podem ser encontrados no código-fonte da aplicação.

### Página de Login
* Na seção Body dessa página foi elaborado um formulário por meio do HTML, o qual é utilizado para enviar os dados do usuário (por meio de uma requisição "POST") que está querendo logar na aplicação para o BackEnd.
* Esse formulário é bem simples e possui apenas 2 campos (além do botão de Login/Submit):
  * Nome de Usuário (userName)
  * Senha (Password)

### Página de Cadastro
* Na seção Body dessa página foi elaborado um formulário por meio do HTML, o qual é utilizado para enviar os dados do usuário (por meio de uma requisição "POST") que está querendo se cadastrar na aplicação para o BackEnd.
* Esse formulário é bem simples e possui apenas 3 campos (além do botão de Login/Submit):
  * Nome de Usuário (userName)
  * Email do Usuário
  * Senha (Password)

### Página de Cadastro de Animais
* Na seção Body dessa página foi elaborado um formulário por meio do HTML, o qual é utilizado para enviar os dados do animal que está para ser cadastrado (por meio de uma requisição "POST") em nossa aplicação ao BackEnd.
* O formulário é um pouco maior se comparado aos outros e possui os seguintes campos, que são todos obrigatórios:
  * Nome do animal
  * Localidade
  * Sexo do animal 
  * Porte do animal
  * Idade do animal
  * Informações extras do animal 
  * Informações de contato do atual dono do animal (Telefone/Email/Rede Social)
  * 3 "slots" para realizar o upload de fotos do animal
* É importante lembrar que o cadastro de animais só pode ser efetuado por um usuário que esteja devidamente logado na aplicação.

### Página de Cadastro de Eventos
* Na seção Body dessa página foi elaborado um formulário por meio do HTML, o qual é utilizado para enviar os dados do animal que está para ser cadastrado (por meio de uma requisição "POST") em nossa aplicação ao BackEnd.
* O formulário é um pouco maior se comparado aos outros e possui os seguintes campos, que são todos obrigatórios:
  * Data do evento (seguindo o formato: AAAA-MM-DD)
  * Informações gerais
  * Informações extras
  * Informações de contato do evento (Telefone/Email/Rede Social)
  * 4 "slots" para realizar o upload de fotos do evento
* É importante lembrar que o cadastro de eventos só pode ser efetuado por um usuário que esteja devidamente logado na aplicação.