# Cidade Ativa — Back-end

API REST responsável pela comunicação entre o aplicativo mobile e o banco de dados do projeto **Cidade Ativa**.

O back-end utiliza **Node.js** e **Express** e é responsável pelas regras do sistema: autenticação, ocorrências urbanas, validação colaborativa, detecção de duplicidades, recuperação de senha e exclusão de conta.

A API está publicada no **Render** (plano gratuito, empacotada em Docker). Depois de um período sem uso, a primeira requisição pode levar cerca de 50 segundos para responder.

## Tecnologias

* Node.js
* Express
* PostgreSQL com PostGIS (`pg`)
* dotenv
* CORS
* bcrypt
* jsonwebtoken
* Docker e Docker Compose

## Banco de dados

O projeto utiliza PostgreSQL hospedado no **Neon**, com a extensão **PostGIS** para consultas geográficas (por exemplo, achar ocorrências num raio de 50 m).

Não é necessário configurar um PostgreSQL local para executar o back-end.

A estrutura do banco fica em `backend/db/`:

```text
schema.sql                              estrutura base (usuários)
migration_ocorrencias.sql               categorias e ocorrências (PostGIS)
migration_categorias_territorio.sql     novas categorias
migration_confirmacoes.sql              confirmações e votos das ocorrências
migration_cancelada.sql                 cancelamento de ocorrências
migration_redefinicao_senha.sql         códigos de recuperação de senha
migration_exclusao_conta.sql            exclusão (anonimização) de conta
pool.js                                 conexão com o banco
```

Tabelas principais: `usuarios`, `categorias` e `ocorrencias`, além das tabelas de confirmações e de códigos de recuperação.

Uma ocorrência passa pelos status `ABERTA`, `EM_VALIDACAO`, `VALIDADA`, `ENVIADA_PREFEITURA`, `EM_ATENDIMENTO`, `RESOLVIDA`, `EXPIRADA` e `DUPLICADA`. As categorias podem ter tempo de expiração.

Alterações na estrutura do banco devem ser registradas em um novo arquivo `migration_*.sql` e aplicadas ao banco do projeto quando necessário.

## Regras de negócio

* 3 confirmações de outros usuários validam a ocorrência (o autor não pode confirmar a própria);
* 2 votos de "resolvido" encerram a ocorrência;
* ao registrar, o sistema avisa quando já existe ocorrência semelhante a menos de 50 m;
* categorias temporárias, como veículo em local proibido, expiram após 4 horas;
* o autor pode cancelar a própria ocorrência.

## Como configurar o projeto

### 1. Clonar o repositório

```bash
git clone https://github.com/Andre-LCs/app-cidade-ativa.git
cd app-cidade-ativa/backend
```

### 2. Configurar o `.env`

Cada integrante deve criar seu próprio arquivo `backend/.env`. Ele **não deve ser enviado para o GitHub**.

Utilize o `.env.example` como referência:

```env
PORT=3000
JWT_SECRET=
DATABASE_HOST=
DATABASE_PORT=5432
DATABASE_NAME=
DATABASE_USER=
DATABASE_PASSWORD=
# e-mail (relay no Google Apps Script)
EMAIL_WEBHOOK_URL=
EMAIL_WEBHOOK_SEGREDO=
```

* `DATABASE_*`: dados de acesso ao PostgreSQL do projeto (Neon);
* `JWT_SECRET`: usado para gerar e validar os tokens JWT;
* `EMAIL_WEBHOOK_URL` e `EMAIL_WEBHOOK_SEGREDO`: relay de e-mail usado na recuperação de senha (veja abaixo).

### 3. Instalar as dependências

```bash
npm install
```

## Executando com Docker

O back-end possui configuração para **Docker** e **Docker Compose**, que padroniza o ambiente do servidor Node.js.

O PostgreSQL **não roda dentro do Docker**: o container continua se conectando ao banco no Neon.

```bash
docker compose up --build
```

O servidor sobe na porta `3000`. Depois que a imagem já foi construída, `--build` só é necessário se o `Dockerfile` ou as dependências mudarem:

```bash
docker compose up
docker compose down
```

## Executando sem Docker

Na pasta `backend`:

```bash
npm install
node index.js
```

Resultado esperado:

```text
Servidor rodando na porta 3000
```

## Verificando o funcionamento

```bash
curl http://localhost:3000/health
```

Resultado esperado:

```json
{
  "status": "ok"
}
```

## Autenticação

O projeto utiliza **JWT**. O middleware de `backend/auth.js` verifica os tokens enviados nas rotas protegidas, no header:

```text
Authorization: Bearer <token>
```

Ao redefinir a senha ou excluir a conta, os tokens emitidos antes deixam de valer em todos os aparelhos.

## API

O contrato oficial da API está em `API.md` (métodos, rotas, dados, autenticação, respostas e erros). Grupos de rotas:

```text
POST   /cadastro
POST   /login
GET    /usuario/me
PUT    /usuario/me
DELETE /usuario/me            exclusão de conta (anonimização)
POST   /recuperar-senha       envia o código por e-mail
POST   /redefinir-senha       troca a senha com o código
GET    /categorias
POST   /ocorrencias
GET    /ocorrencias
GET    /ocorrencias/publicas  mapa público
GET    /ocorrencias/proximas  checagem de duplicidade
GET    /ocorrencias/versao    identificador de mudança
POST   /ocorrencias/:id/confirmacoes
DELETE /ocorrencias/:id       cancelamento
GET    /health
```

## Recuperação de senha e e-mail

A recuperação é feita em duas etapas, com um código de 6 dígitos válido por 15 minutos. A resposta é sempre a mesma exista ou não o e-mail (para não revelar quem tem conta), um novo código só pode ser pedido após 60 segundos e o código é bloqueado após 5 tentativas erradas.

O plano gratuito do Render bloqueia SMTP, então o envio usa HTTPS por meio de um relay em **Google Apps Script**, que envia pelo Gmail do grupo. O código do relay está em `docs/apps-script-email.gs` e a integração em `backend/email.js`.

## Estrutura atual

```text
backend/
├── db/
│   ├── pool.js
│   ├── schema.sql
│   └── migration_*.sql
├── routes/
│   ├── cadastro.js
│   ├── login.js
│   ├── usuario.js
│   ├── categorias.js
│   ├── ocorrencias.js
│   └── recuperacao.js
├── .dockerignore
├── .env.example
├── auth.js
├── email.js
├── Dockerfile
├── docker-compose.yml
├── index.js
├── package.json
├── package-lock.json
└── README.md
```

## Organização do desenvolvimento

Cada integrante trabalha em uma branch própria:

```bash
git checkout main
git pull origin main
git checkout -b feature/nome-da-tarefa
```

Depois de finalizar:

```bash
git add .
git commit -m "Descrição da alteração"
git push -u origin feature/nome-da-tarefa
```

Depois, abrir um **Pull Request** para `main`.

## Segurança

Informações sensíveis não devem ser commitadas. O `.env` é ignorado pelo Git e pelo Docker (`.gitignore` e `.dockerignore`).

Nunca colocar no código-fonte:

* senha ou dados de acesso do banco;
* `JWT_SECRET`;
* `EMAIL_WEBHOOK_URL` e `EMAIL_WEBHOOK_SEGREDO`;
* outras credenciais ou tokens.

As senhas são armazenadas apenas como hash (bcrypt) e nunca retornadas pela API.
