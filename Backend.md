# Backend
Para a construção do backend, decidimos fazer o uso de Node+Express, se inspirando no [Tic-Tac-Toe](https://github.com/zsmn/Tic-Tac-Toe) que já havíamos desenvolvido para uma das entregas da disciplina.
Portanto, seguindo os [tutoriais](https://www.youtube.com/watch?v=BN_8bCfVp88) fornecidos, conseguimos estruturar o nosso backend, definindo as rotas para a aplicação, consultas no banco de dados, sistema de autenticação (usando uma espécie de middleware discutido nos tutoriais) e também um sistema para criptografar as senhas dos usuários registrados. 

## Estrutura inicial
Inicialmente, definimos um arquivo `index.js` que conterá a inicialização do Express e também iniciará o listen na porta onde nossa aplicação será hospedada. Também instanciamos o módulo `body-parser` para que pudéssemos fazer o parse propriamente dito das mensagens de requisição do usuário.

```javascript
const express = require('express');
const bodyParser = require('body-parser');

const app = express();

app.use(bodyParser.json());
app.use(bodyParser.urlencoded({ extended: false }));

app.listen(process.env.PORT || 3000);
```

Uma vez feito isso, realizamos alguns testes definindo rotas no próprio `index.js` e obtivemos alguns problemas com `CORS` (Cross Origin References). Então, vendo algumas dicas em fóruns de tecnologia como o [StackOverflow](stackoverflow.com) descobrimos que era apenas acrescentar alguns cabeçalhos nas respostas que o servidor iria encaminhar ao cliente que tudo estaria resolvido, então ficamos, ao fim da aplicação inicial, com o seguinte:

```javascript
const express = require('express');
const bodyParser = require('body-parser');

const app = express();

app.use(bodyParser.json());
app.use(bodyParser.urlencoded({ extended: false }));

app.use((req, res, next) => {
    res.header('Access-Control-Allow-Origin', '*');
    res.setHeader("Access-Control-Allow-Methods", "POST, GET");
    res.setHeader("Access-Control-Max-Age", "3600");
    res.setHeader("Access-Control-Allow-Headers", "Content-Type, Access-Control-Allow-Headers, Authorization, X-Requested-With");
    next();
});

app.listen(process.env.PORT || 3000);
```

Feito isso, tinhamos a nossa estrutura inicial e já podiamos começar a fazer as rotas! =D

## Banco de dados e schemas
### Banco de dados
Como estávamos fazendo toda a hospedagem em nuvem, também estávamos a procura de um serviço **gratuito** de hospedagem na nuvem para poder atender às nossas necessidades. Sendo assim, após algumas pesquisas optamos por escolher o [MongoDB Atlas](https://www.mongodb.com/cloud/atlas). Um ponto interessante desse serviço foi a possibilidade de poder escolher também a região onde iríamos fazer a hospedagem do nosso banco de dados, então escolhemos em São Paulo para poder ficar com um pouquinho menos de delay nos nossos testes.

![Atlas cloud sandbox](https://github.com/zsmn/adota.ai/blob/main/assets/atlas.png)

Uma vez logado no Atlas, você tem acesso ao seu banco de dados na cloud e pode pegar o endereço de acesso que será posteriormente utilizado na aplicação no back-end. Para isso, inclusive, utilizamos o `Mongoose` para poder tanto facilitar a comunicação quanto também permitir a criação de Schemas (estruturas de dados já pré-definidas), o que facilitou e **MUITO** o registro e consulta dos dados.

Então, para a conexão com o nosso banco de dados utilizando `Mongoose`, nós fizemos o uso de algumas variáveis de ambientes do [HerokuApp](herokuapp.com) para poder salvar dados importantes como a senha para conexão ao banco de dados. Portanto, criamos um arquivo `index.js` em uma pasta `database` que contém o seguinte script para a conexão com o banco:

```javascript
const mongoose = require('mongoose');

mongoose.connect('mongodb+srv://<bddname>:<password>@cluster0.mjf69.mongodb.net/<tablename>?retryWrites=true&w=majority', { useNewUrlParser: true, useUnifiedTopology: true });
mongoose.Promise = global.Promise;

module.exports = mongoose;
```

Onde `bddname`, `password` e `tablename` são variáveis de ambiente que definimos na criação da aplicação cloud.

### Schemas
Para organizar todos os nossos dados, criamos (também utilizando o `Mongoose`) alguns schemas, que são como "pré-definições de um conjunto de dados". Com esses schemas, pudemos criar, popular e padronizar todo o nosso banco de dados, permitindo que as consultas não precisem fazer checagens adicionais para verificar se um campo existe ou não.

Portanto, como trabalhamos com 3 tipos de dados específicos (eventos, animais e usuários), criamos 3 schemas, um para cada um.

#### Usuário
O usuário é de longe o schema que mais demandou algumas necessidades específicas: precisavamos garantir criptografia da senha. Mas, para essa difícil tarefa, conseguimos fazer uso de uma biblioteca chamada `bcryptjs`, que junto a uma senha `secret` md5 para a hash que também definimos nas variáveis de ambiente, conseguiu fazer todo o trabalho de criptografia e descriptografia.

Portanto, ficamos com o seguinte schema para o usuário, definido no arquivo `user.js`:

```javascript
const mongoose = require('../database');
const bcryptjs = require('bcryptjs');

const UserSchema = new mongoose.Schema({
    username: {
        type: String,
        unique: true,
        required: true
    },
    email: {
        type: String,
        unique: true,
        required: true,
        lowercase: true
    },
    password: {
        type: String,
        required: true,
        select: false
    },
    createdAt: {
        type: Date,
        default: Date.now
    }
});

UserSchema.pre('save', async function(next) {
    const hash = await bcryptjs.hash(this.password, 10);
    this.password = hash;

    next();
});

const User = mongoose.model('User', UserSchema);

module.exports = User;
```

Com o uso do método `pre` conseguimos antes de realizar o salvamento em banco de dados, criptografar a senha do usuário, permitindo que ele já entre no banco de dados totalmente criptografado e evitando alguns possíveis furos.

#### Eventos
Já tendo passado um pouco a dor de cabeça de ter que fazer todo o esquema de criptografia dos usuários registrados, levamos outro problema para a mesa: os eventos (e assim também os animais) requerem o armazenamento de imagens... e (literalmente) não fazíamos a menor ideia de como começar a fazer esse tipo de armazenamento. Após muitas pesquisas, achamos que a melhor maneira seria transformar as imagens recebidas dos usuários para `base64` e armazená-las em uma variável do tipo `Buffer` no schema... e funcionou!
Bom, vamos deixar um pouco de como foi feita essa conversão com o pessoal do front-end, mas foi bem moleza hehe

Portanto, analogamente ao usuário, criamos um arquivo `events.js` onde definidos o seguinte schema:

```javascript
const mongoose = require('../database');

const EventSchema = new mongoose.Schema({
    eventDate: {
        type: Date,
        required: true
    },
    generalInfo: {
        type: String,
        required: true
    },
    extraInfo:{
        type: String,
        required: true
    },
    ownerContact:{
        type: String,
        required: true
    },
    photos: {
        type: Array,
        contentType: Buffer,
        required: true
    },
    createdAt: {
        type: Date,
        default: Date.now
    }
});

const Event = mongoose.model('Event', EventSchema);

module.exports = Event;
```

Nesse schema aqui não tem muita magia: ele é bem simples mesmo, com todas as informações que precisamos para definir um evento: Data do evento, informações gerais, informações extras, contato do dono e algumas fotos =D

#### Animais
Bom, já tendo spoilado a dor e sofrimento para pensar em como armazenar as imagens, definir o schema para os animais não teve nenhum trabalho. Basicamente, um puro e lindo ctrl+c ctrl+v no schema anterior alterando os nomes já bastou (não façam isso em casa, crianças).

Analogamente aos dois anteriores, criamos um arquivo `pets.js` para definir o schema:

```javascript
const mongoose = require('../database');

const PetSchema = new mongoose.Schema({
    animalName: {
        type: String,
        required: true
    },
    locality: {
        type: String,
        required: true
    },
    sex:{
        type: String,
        required: true
    },
    size:{
        type: String,
        required: true
    },
    age:{
        type: String,
        required: true
    },
    info:{
        type: String,
        required: true
    },
    contact:{
        type: String,
        required: true
    },
    photos: {
        type: Array,
        contentType: Buffer,
        required: true
    },
    createdAt: {
        type: Date,
        default: Date.now
    }
});

const Pet = mongoose.model('Pet', PetSchema);

module.exports = Pet;
```

Nele armazenamos as informações cruciais para o cadastro dos pets no nosso sistema: o nome do animal, sua localidade, sexo, porte, idade, informações, contato e algumas fotos (muito fofinhas, por sinal).

## Rotas

