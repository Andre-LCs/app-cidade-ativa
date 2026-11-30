# Cidade Ativa — Front-end

Aplicativo mobile do projeto **Cidade Ativa**, desenvolvido com React Native, Expo (SDK 57) e TypeScript.

O front-end cuida da interface e das interações com o usuário: cadastro, login, recuperação de senha, mapa, registro de ocorrências com foto e localização, acompanhamento das próprias ocorrências e perfil.

## Tecnologias

* React Native e Expo (SDK 57)
* Expo Router
* TypeScript
* Expo Secure Store (guarda o token)
* Expo Location e Expo Image Picker (localização e fotos)
* react-native-webview, com Leaflet e OpenStreetMap (mapa, sem chave de API)
* Cloudinary (upload das fotos, feito direto pelo app)
* EAS Build (geração do APK Android)

## Instalar o aplicativo de teste (Android)

A versão de teste é distribuída pelo Firebase App Distribution (1.4.0):

https://appdistribution.firebase.dev/i/42b6299c6c967387

Aceite o convite com sua conta Google e instale o APK. A API roda em plano gratuito, então a primeira requisição pode levar cerca de 50 segundos. O app mostra um aviso enquanto o servidor acorda.

## Como executar o projeto

### Pré-requisitos

* Node.js e Git instalados;
* acesso ao repositório do projeto;
* back-end em execução (local ou o publicado no Render).

### 1. Clonar o repositório

```bash
git clone https://github.com/Andre-LCs/app-cidade-ativa.git
cd app-cidade-ativa/frontend
```

### 2. Instalar as dependências

```bash
npm install
```

### 3. Configurar o `.env`

Crie `frontend/.env` a partir do `.env.example`:

```env
EXPO_PUBLIC_CLOUDINARY_CLOUD_NAME=
EXPO_PUBLIC_CLOUDINARY_UPLOAD_PRESET=
EXPO_PUBLIC_API_URL=http://localhost:3000
```

* `EXPO_PUBLIC_API_URL`: endereço da API;
* `EXPO_PUBLIC_CLOUDINARY_*`: nome da conta e preset de upload (unsigned) do Cloudinary, usados no envio das fotos.

O `.env` não deve ser enviado para o GitHub.

### 4. Iniciar o projeto

```bash
npx expo start
```

O app usa módulos nativos (mapa, câmera, localização), então o caminho mais fiel é um build de desenvolvimento ou o APK:

```bash
npm run android
```

Para gerar o APK com o EAS Build, use os perfis definidos em `eas.json` (`preview` e `production`).

### Observação sobre dispositivos físicos

Em um celular físico, `localhost` é o próprio celular. Aponte `EXPO_PUBLIC_API_URL` para o IP do computador na rede local (por exemplo, `http://192.168.0.15:3000`) ou para a API publicada no Render.

## Estrutura do projeto

```text
frontend/
├── src/
│   ├── app/
│   │   ├── _layout.tsx
│   │   ├── index.tsx
│   │   ├── login.tsx
│   │   ├── cadastro.tsx
│   │   ├── recuperar-senha.tsx
│   │   ├── mapa.tsx
│   │   ├── nova-ocorrencia.tsx
│   │   ├── minhas-ocorrencias.tsx
│   │   └── perfil.tsx
│   ├── components/
│   │   ├── auth/
│   │   └── ui/          Avisos, BotaoTema, FundoHorizonte
│   ├── services/
│   │   ├── api.ts
│   │   ├── cloudinary.ts
│   │   ├── atualizacaoAutomatica.ts
│   │   └── tokenStorage.ts
│   ├── theme/           tema claro e escuro
│   └── types/
├── assets/
├── android/
├── app.json
├── eas.json
├── design-tokens.md
├── package.json
└── tsconfig.json
```

### `src/app`

Telas e rotas, com o **Expo Router** (cada arquivo é uma rota):

* `index.tsx`: tela inicial;
* `login.tsx`, `cadastro.tsx` e `recuperar-senha.tsx`: acesso e recuperação de senha por código enviado por e-mail;
* `mapa.tsx`: mapa público com as ocorrências (Leaflet e OpenStreetMap numa WebView), com agrupamento de marcadores e confirmação de ocorrências;
* `nova-ocorrencia.tsx`: registro com foto, localização e categoria, com aviso de possível duplicada;
* `minhas-ocorrencias.tsx`: ocorrências do próprio usuário, com cancelamento;
* `perfil.tsx`: edição de perfil e exclusão de conta (com confirmação por senha);
* `_layout.tsx`: configuração das rotas.

### `src/services`

* `api.ts`: comunicação com a API (usa `EXPO_PUBLIC_API_URL`);
* `cloudinary.ts`: envia a foto direto ao Cloudinary e devolve o link público;
* `atualizacaoAutomatica.ts`: atualização automática: consulta `GET /ocorrencias/versao` a cada 20 s e recarrega só se algo mudou;
* `tokenStorage.ts`: guarda e recupera o token com Expo Secure Store.

### `src/components` e `src/theme`

Componentes reutilizáveis (avisos próprios em forma de toast e painel, botão de tema, fundo) e o provedor de tema claro/escuro.

## Comunicação com o back-end

```text
Tela → Service (api.ts) → API REST → Back-end → PostgreSQL / Neon
```

O front-end **não acessa diretamente o banco de dados**. As fotos são a exceção de rota: vão direto ao Cloudinary, e a API recebe apenas o link.

## Autenticação

Após o login, o token JWT é guardado com `tokenStorage` (Expo Secure Store) e enviado nas rotas protegidas:

```text
Authorization: Bearer <token>
```

O front-end não gera nem valida o JWT. Isso é responsabilidade do back-end.

## API

Antes de implementar uma integração, consulte o `API.md` na raiz do repositório. O front-end segue esse contrato.

## Organização do desenvolvimento

Cada integrante trabalha em uma branch própria:

```bash
git checkout main
git pull origin main
git checkout -b feature/nova-funcionalidade
```

Depois de finalizar:

```bash
git add .
git commit -m "Descrição da alteração"
git push -u origin feature/nova-funcionalidade
```

Depois, abrir um Pull Request para `main`.

## Estado atual

Versão 1.4.0. Implementados: cadastro, login, recuperação de senha, mapa público, registro de ocorrências com foto e localização, aviso de duplicidade, confirmação e votos de "resolvido", minhas ocorrências, edição de perfil, exclusão de conta e tema claro/escuro. Testado em aparelho físico Android.

## Design

As telas seguem os mockups do Figma. O arquivo `design-tokens.md` reúne cores, tipografia e medidas.

Figma: https://www.figma.com/design/gQVnzJbtrGp8rH1HN0RVRZ/Untitled?node-id=0-1&t=cTD4YmV6RVV8kNsH-1
