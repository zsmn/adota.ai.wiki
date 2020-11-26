# Backend
Para a construção do backend, decidimos fazer o uso de Node+Express, se inspirando no [Tic-Tac-Toe](https://github.com/zsmn/Tic-Tac-Toe) que já havíamos desenvolvido para uma das entregas da disciplina.
Portanto, seguindo os [tutoriais](https://www.youtube.com/watch?v=BN_8bCfVp88) fornecidos, conseguimos estruturar o nosso backend, definindo as rotas para a aplicação, consultas no banco de dados, sistema de autenticação (usando uma espécie de middleware discutido nos tutoriais) e também um sistema para criptografar as senhas dos usuários registrados. 

A documentação da nossa API também pode ser encontrada no [Swagger](https://app.swaggerhub.com/apis/zsmn/Adota.ai/1.0.0-oas3).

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

Uma vez feito isso, realizamos alguns testes definindo rotas no próprio `index.js` e obtivemos alguns problemas com `CORS` (Cross Origin References). Então, vendo algumas dicas em fóruns de tecnologia como o [StackOverflow](stackoverflow.com) descobrimos que era apenas acrescentar o pacote `cors` e permitir que o nosso app o usasse. Um segundo problema também foi com o tamanho dos cabeçalhos enviados, então limitamos a 3mb para evitar algum erro de imagens gigantescas sendo carregadas.

Então ficamos, ao fim da aplicação inicial, com o seguinte:

```javascript
const express = require('express');
const bodyParser = require('body-parser');
const cors = require('cors');
const app = express();

app.use(bodyParser.json({limit: '3mb'}));
app.use(bodyParser.urlencoded({limit: '3mb', extended: true}));
app.use(cors());


require('./controllers/authController')(app);
require('./controllers/petController')(app);
require('./controllers/eventController')(app);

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
    userId: {
        type: String,
        required: true
    },
    deleted: {
        type: Boolean,
        default: false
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

Também vale ressaltar os campos de `userId` e `deleted`, onde podemos ter controle do usuário que criou o evento para futura deleção e também temos a opção de soft delete.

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
    userId: {
        type: String,
        required: true
    },
    deleted: {
        type: Boolean,
        default: false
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

Uma coisa que vale a pena observar aqui é que também registramos o id do usuário que cadastrou o pet. Isso vai permitir que nós possamos no futuro permitir que o dono do pet para adoção possa removê-lo. Com recomendações também optamos por manter um booleano que registra se o pet foi deletado ou não (soft delete), o que permite que mesmo deletado possamos manter ele no sistema para possíveis gráficos de adoção no futuro =D

## Rotas
A _cerejinha_ do bolo são as rotas! Sem elas, não conseguiriamos estar aqui hoje... Basicamente, as rotas são (literalmente) rotas de consulta na sua aplicação backend. Usamos elas para poder receber as requisições do usuário, processar e devolver (ou não) uma resposta.

Na nossa aplicação, definimos algumas ações que utilizam rotas e vamos descrevê-las a seguir =)

### Autenticação
As ações de autenticação envolvem mais a parte de login e cadastro do usuário. Essa aqui de longe foi a rota mais difícil de fazer, pois tivemos não só que trabalhar com a questão da descriptografia (usando a amável `bcryptjs`) para consultas no banco de dados como também utilizar uma nova biblioteca no pedaço: a `jsonwebtoken`, que permitiu que enviássemos tokens de autenticação para o usuário uma vez logado poder realizar cadastro de pets e eventos.

Portanto, criamos uma pasta nomeada `controllers` para armazenar os controladores de rota da nossa aplicação. Para autenticação, criamos o `authController.js`, que inicialmente ficou com a seguinte cara:

```javascript
const express = require('express');
const bcrypt = require('bcryptjs')
const jwt = require('jsonwebtoken')
const User = require('../models/user.js');

const router = express.Router();

module.exports = app => app.use('/auth', router);
```

Com isso, conseguimos incluir as bibliotecas necessárias para o desenvolvimento, criar o `router` para a criação de rota e também reservamos o diretório `/auth` para essas rotas de autenticação.

#### Rota de registro (`POST /auth/register`)
Então, para a rota de registro, temos que obter os campos necessários já definidos no schema (username, email e password). A seguir, fazemos uma checagem no banco de dados se o usuário já não foi cadastrado, retornando mensagens de `bad request` para o usuário em caso positivo.

Em caso contrário, fazemos o registro no banco de dados, onde o nosso schema já fica responsável por fazer a criptografia como descrevemos anteriormente. Logo, a nossa rota ficou definida como o seguinte:

```javascript
router.post('/register', async (req, res) => {
    const { email } = req.body;

    try{
        if(await User.findOne({ email }))
            return res.status(400).send({ error: 'User already exists '});

        const user = await User.create(req.body);

        user.password = undefined;

        return res.status(200).send({ user });
    }
    catch (err) {
        return res.status(400).send({ error: 'Registration failed' });
    }
});
```

#### Rota de delete (`POST /auth/delete`)
Para essa rota em especifico, o foco é basicamente permitir que um usuário cadastrado e autenticado no sistema possa deletar sua conta ;(
Apesar de achar que **nenhum** usuário cometerá tamanho ultraje (_O_O) essa rota foi criada basicamente com este objetivo. Basicamente, recebemos a ação POST na rota `/auth/delete` e através de uma autenticação (que falaremos depois) conseguimos consultar o id do usuário que fez a requisição e realizar a operação de delete.

Também aproveitamos a rotina para fazer soft-delete nos pets e eventos cadastrados por esse usuário.

```javascript
router.post('/delete', authMiddleware, async (req, res) => {
    try{
        const user = await User.findOne({_id: req.userId})

        if(!user) res.status(400).send({ error: 'Could not find an user with that id' });

        // Delete user and pets & events associated to him
        await User.deleteOne({ _id: req.userId })
        await Pet.updateOne({ userId: req.userId }, { $set: { deleted: true }})
        await Event.updateOne({ userId: req.userId }, { $set: { deleted: true }})

        res.status(200).send({ user });
    }
    catch (err) {
        res.status(400).send({ error: 'Request failed' });
    }
});
```

#### Rota de login (`POST /auth/authenticate`)
Para fazer o login, sofremos, choramos, lutamos, mas conseguimos. A maior dificuldade aqui estava em criptografar a senha para pesquisa e também em retornar um token para o usuário, mas nada que as nossas conhecidas `bcryptjs` e `jsonwebtoken` não nos ajudassem =D

Nesse caso, recebemos o `username` e `password` do usuário, onde procuramos primeiro por um usuário `username` e, em seguida, pegamos a senha digitada, criptografamos e comparamos com a criptografada que está registrada no nosso banco de dados, tudo isso se fazendo uso do método `compare` da `bcryptjs`, que foi sem dúvidas uma mão na roda.

Uma vez consultado e comprovado que os dados foram digitados com sucesso, criamos um token tomando como base o `_id` (que é único para cada registro) e retornamos os dados para o usuário. Portanto, nossa rota ficou mais ou menos assim:

```javascript
router.post('/authenticate', async (req, res) => {
    const { username, password } = req.body;

    try{
        const user = await User.findOne({ username }).select('+password');

        if(!user)
            return res.status(400).send({ error: 'User not found'});

        if(!await bcrypt.compare(password, user.password))
            return res.status(400).send({error: 'Invalid password'});

        user.password = undefined;

        const token = jwt.sign({ id: user.id }, process.env.SECRET_MD5, {
            expiresIn: 86400
        });

        res.status(200).send({ user, token });
    }
    catch (err){
        return res.status(400).send({ error: 'Login failed'});
    }
});
```

#### Rota de requisição de nome de usuário (`POST /auth/requestuser`)
Como fizemos um sistema de login, para mostrar que o usuário está logado no nosso site, optamos por fazer uma nova rota de autenticação, onde o usuário envia seu token registrado e o servidor tenta descobrir não só se esse token está válido, como também tenta descobrir a qual `_id` o token está associado. Uma vez tendo acesso ao `_id`, como ele é único, conseguimos descobrir o `username` do nosso usuário e, portanto, mostrar seu nome no header do site (indicando que ele está logado no sistema).

Portanto, essa rota ficou definida como a seguir:

```javascript
router.post('/requestuser', async (req, res) => {
    //const { body } = req.body.token;
    const reqToken = req.body.token;
    const parts = reqToken.split(' ');
    const [ bearer, token ] = parts;

    var id = null;
    try{
        jwt.verify(token, process.env.SECRET_MD5, (err, decoded) => {
            if (err)
                return res.status(401).send({error: 'Token invalid'});
    
            id = decoded.id;
        })

        const user = await User.findOne({ _id: id });
        res.status(200).send({ username: user.username });
    }
    catch (err){
        return res.status(400).send({ error: 'Could not find user' });
    }
});
```

### Middleware
Antes de falar das outras rotas, vale muito a pena dar uma olhada nesse middleware construído. Basicamente, sua funcionalidade é evitar que usuários com tokens invalidos no sistema realizem ações que requisitem autenticação, como o cadastro de animais e de eventos.

Para isso, nos usamos de um artifício interessante das requisições com Express que é a possibilidade de fazer uma espécie de pré-processamento na requisição, da mesma forma que fizemos com o problema do `CORS - Cross Origin` que descrevemos no começo dessa página.

Uma vez com isso em mente, podemos para cada requisição feita para as funcionalidades que precisem de autenticação, nos utilizar de um middleware que faz uma sequência de verificações no token digitado para garantir que ele é válido e que pode ser usado no sistema, o que nos permitiu garantir bastante segurança para as ações onde esse tipo de proteção era necessária.

Então, criamos um arquivo chamado `auth.js` que faz todo esse processamento:

```javascript
const jwt = require('jsonwebtoken');

module.exports = (req, res, next) => {
    const authHeader = req.headers.authorization;

    if (!authHeader)
        return res.status(401).send({ error: 'No token provided'});

    const parts = authHeader.split(' ');

    if(!parts.length === 2)
        return res.status(401).send({ error: 'Token error'});

    const [ scheme, token ] = parts;

    if(!/^Bearer$/i.test(scheme))
        return res.status(401).send({ error: 'Token malformatted'});

    jwt.verify(token, process.env.SECRET_MD5, (err, decoded) => {
        if (err)
            return res.status(401).send({error: 'Token invalid'});

        req.userId = decoded.id;
        return next();
    })
};
```

Como o token é enviado como header na mensagem, obtemos ele no header, realizamos uma sequência de comparações para garantir o formato e depois comparações para garantir que o token é válido (ou seja, que retorna um `_id` registrado no sistema) usando a nossa chave MD5 secreta.

Tendo isso em mente, podemos seguir para as próximas rotas e ver como que essa funcionalidade é utilizada =D 

### Pets
Para as rotas de pets, seguimos mais ou menos o mesmo modelo de base que criamos para as rotas voltadas para ações de autenticação. A diferença aqui naturalmente é que incluímos o schema referente aos pets e também não precisamos de todos aqueles tratamentos para criptografia e token... quer dizer, vamos precisar do nobre token! Mas, em termos de base, temos o seguinte:

```javascript
const express = require('express');
const authMiddleware = require('../middlewares/auth');
const Pet = require('../models/pets.js');

const router = express.Router();

module.exports = app => app.use('/pet', router);
```

Bem parecido, não? Mas aqui, reservamos o `/pet` para podermos fazer nossas rotas com uma certa exclusividade. Então, vamos dar uma olhada nas rotas que construímos para os pets:

#### Rota de consulta (`GET /pet/`)
Essa rota aqui foi a mais tranquilinha depois de tanto sofrimento... basicamente, apenas consultar todos os pets registrados que ainda não foram deletados e retornar para o usuário.
Não tem muito segredo aqui, então a nossa rota ficou descrita da seguinte forma:

```javascript
router.get('/', async (req, res) => {
    try{
        const pets = await Pet.find({ deleted: false });

        return res.status(200).send({ pets });
    }
    catch (err){
        return res.status(400).send({ error: 'Request failed' });
    }
});
```

#### Rota de registro (`POST /pet/register`)
Bom, aqui a brincadeira é mais legal. Como citamos no começo, temos que fazer o uso de token para realizar algumas operações no sistema que precisem da autenticação provida por ele. Como discutimos no middleware, criamos o método `authMiddleware` que seria responsável por fazer todo o pré-processamento de token e garantir que o usuário está autenticado antes de realizar a operação desejada.

Ah, outra coisa interessante é que o middleware nos permite saber o id do usuário que requisitou a ação, então podemos usar esse id para preencher o campo `userId` definido no schema do pet =)

Para isso, simplesmente passamos esse método como argumento na nossa função de registro que ele vai cuidar de tudo! Fica bem simples... mas, basicamente, o cadastro de pets é bem parecido com o cadastro de usuários que já mostramos anteriormente, então sem muitos segredos, a rota de registro ficou definida da seguinte maneira:

```javascript
router.post('/register', authMiddleware, async (req, res) => {
    req.body.userId = req.userId
    try{
        const pet = await Pet.create(req.body);

        return res.status(200).send({ pet });
    }
    catch (err) {
        return res.status(400).send({ error: 'Pet registration failed' });
    }
});
```

#### Rota de delete (`POST /pet/delete/:petId`)
Criamos essa rota especificamente para fazer a deleção de pets cadastrados em nosso sistema. Ela é um pouco mais complicada porque precisamos não só saber o identificador único do pet que desejamos deletar (já que esse é o único atributo que nos permite identificar unicamente o pet) como também precisamos dar um jeito de permitir autenticação e **garantir** que o único que pode deletar o animal é o usuário que o cadastrou.

Como já resolvemos esse problema previamente no schema e também na rota de registro, podemos fazer um esquema semelhante para comparar se o `userId` registrado no pet é igual ao `userId` descriptografado: simplesmente comparar os dois.

Uma vez essa comparação tendo sido válida, fazemos o update do pet para modificar a variável `deleted` para `true`, o que permite que possamos aplicar o soft delete e impossibilitar esse pet de aparecer nas consultas get (devido ao filtro que aplicamos).

Com isso, nossa rota de delete ficou descrita da seguinte forma:

```javascript
router.delete('/delete/:petId', authMiddleware, async (req, res) => {
    const _id = req.params.petId.toString()

    try{
        const pet = await Pet.findOne({_id: _id})

        if(!pet) res.status(400).send({ error: 'Could not find an pet with that id '});

        if(pet.userId == req.userId){
            await Pet.updateOne({ _id: _id }, { $set: { deleted: true }})
            res.status(200).send({ pet });
        }
        else{
            res.status(401).send({ error: 'You dont have authorization for that' });
        }
    }
    catch (err) {
        res.status(400).send({ error: 'Request failed' });
    }
});
```

### Eventos
Bom... aqui também não vamos ter muitos segredos pois já spoilamos tudo nas sessões anteriores hehe

Temos uma estrutura inicial basicamente igual a de pets, já que temos que tratar basicamente dos mesmos problemas de garantia de autenticação, logo o que vai mudar é só basicamente a importação de schema:

```javascript
const express = require('express');
const authMiddleware = require('../middlewares/auth');
const Event = require('../models/events.js');

const router = express.Router();

module.exports = app => app.use('/event', router);
```

Mais uma vez, aqui estamos pegando o `/event` para poder utilizar com exclusividade nesse controlador de rotas.

#### Rota de consulta (`GET /event/`)
Aqui, mais uma comemoração de rota bem tranquilinha como foi a de consulta dos pets. Também, sem muitos segredos, definimos essa rota da seguinte maneira:

```javascript
router.get('/', async (req, res) => {
    try{
        const pets = await Pet.find({ deleted: false });

        return res.status(200).send({ pets });
    }
    catch (err){
        return res.status(400).send({ error: 'Request failed' });
    }
});
```

#### Rota de cadastro (`POST /event/register`)
Já tendo spoilado todo o processo no registro dos pets, fica um pouco sem graça falar sobre o mesmo aqui... mas basicamente essa rota vai funcionar da mesma maneira: passamos `authMiddleware` como argumento (logo, ele fica responsável por fazer todo o tratamento de autenticação de token) e, depois, fazemos o cadastro propriamente dito do evento com as informações enviadas pelo usuário no corpo da requisição.

Aqui também temos o mesmo esquema de requisitar o id de usuário antes de poder fazer o registro, dessa forma futuramente podemos usar esse dado na operação de delete.

Logo, essa nossa rota ficou descrita da seguinte maneira:

```javascript
router.post('/register', authMiddleware, async (req, res) => {
    req.body.userId = req.userId
    
    try{
        const pet = await Pet.create(req.body);

        return res.status(200).send({ pet });
    }
    catch (err) {
        return res.status(400).send({ error: 'Pet registration failed' });
    }
});
```

#### Rota de cadastro (`POST /event/delete/:eventId`)
Como já bem descrito quando falamos dessa mesma rota nos pets, ela foi criada com o objetivo de deletar eventos já cadastrado no nosso sistema. Poupando uma redefinição, é basicamente no mesmo sentido: obter o id do usuário, comparar com o id associado ao evento registrado: se forem iguais, permite a deleção (com soft delete); caso contrário apenas damos acesso não autorizado.

Com isso, nossa rota de delete para eventos ficou descrita da seguinte forma:

```javascript
router.post('/delete/:eventId', authMiddleware, async (req, res) => {
    const _id = req.params.eventId.toString()
    
    try{
        const event = await Event.findOne({_id: _id})

        if(!event) res.status(400).send({ error: 'Could not find an event with that id '});

        if(event.userId == req.userId){
            await Event.updateOne({ _id: _id }, { $set: { deleted: true }})
            res.status(200).send({ event });
        }
        else{
            res.status(401).send({ error: 'You dont have authorization for that' });
        }
    }
    catch (err) {
        res.status(400).send({ error: 'Request failed' });
    }
});
```