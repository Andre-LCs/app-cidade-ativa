# Cidade Ativa

Aplicativo mobile de denúncia e mapeamento colaborativo de problemas urbanos, como buracos, iluminação deficiente, lixo, mato alto e veículos em local proibido.

Qualquer pessoa registra um problema da cidade por meio de uma foto e da localização do ocorrido. Os registros aparecem em um mapa, e outros usuários podem confirmar a ocorrência ou marcá-la como resolvida, dando aos órgãos públicos uma visão mais clara e pré-validada dos problemas de cada região.

Projeto integrador da disciplina de Programação Mobile (Uniceplac), grupo G8, apresentado em 24/11/2026.

## Integrantes

* André Lucas Aquino Carneiro e Silva
* Felipe Rogério Pereira Soares
* Gabriely Rocha Nascimento
* Jadson Lopes Fonseca
* Karla Léa Nascimento Querre
* Matheus Fernandes Cardoso da Conceição
* Rafael Ferreira Tassinari
* Ruan Evangelista Gomes
* Tuliane Lima Carneiro
* Luiz Fillpy Rodrigues Ferreira

## Contexto e problema

Buracos, desníveis e falta de iluminação adequada são problemas frequentes nas cidades brasileiras, como aponta o Censo Demográfico 2022 do IBGE. Manter essa infraestrutura custa caro: o Governo do Distrito Federal aplicou mais de R$ 1,7 bilhão na recuperação de vias desde 2019, e o programa estadual de infraestrutura urbana de Goiás já ultrapassou R$ 513,8 milhões desde 2021, incluindo obras no Entorno do DF.

O Cidade Ativa propõe que a própria população registre e valide esses problemas, organizando as demandas antes de chegarem ao poder público.

## Funcionalidades

* Cadastro, login e edição de perfil;
* Recuperação de senha por e-mail, com código de 6 dígitos válido por 15 minutos;
* Exclusão de conta, com anonimização dos dados pessoais;
* Registro de ocorrências com foto, localização do celular e categoria (buraco na via, iluminação pública, lixo/entulho e outras);
* Visualização das ocorrências em um mapa público, com agrupamento de marcadores;
* Tela "Minhas ocorrências", com a possibilidade de cancelar um registro próprio;
* Tema claro e escuro;
* Validação coletiva: 3 confirmações de usuários validam a ocorrência;
* Encerramento colaborativo: 2 votos de "resolvido" encerram a ocorrência;
* Aviso de possível ocorrência duplicada para registros a menos de 50 m;
* Ocorrências do tipo veículo expiram após 4 horas, por serem temporárias;
* Armazenamento externo das imagens, enviadas pelo aplicativo direto para o Cloudinary.

## Testar o aplicativo (Android)

A versão de teste é distribuída pelo Firebase App Distribution (versão 1.4.0, grupo `testadores-g8`). Para instalar:

1. Abra o link de convite no celular Android: https://appdistribution.firebase.dev/i/42b6299c6c967387
2. Entre com sua conta Google e aceite o convite.
3. Baixe e instale o APK pela página do Firebase. Quem for adicionado ao grupo também recebe o APK da versão mais recente por e-mail.

Observação: a API roda em plano gratuito no Render e pode levar cerca de 50 segundos para responder à primeira requisição depois de um período sem uso.

## Arquitetura

A arquitetura segue o modelo em três camadas: aplicação mobile, API REST e banco de dados relacional com suporte geoespacial.

```text
Aplicativo Mobile (Expo / React Native) ──→ Cloudinary (upload das fotos)
              ↓
      API REST (Docker, Render) ──→ Google Apps Script (envio de e-mail)
              ↓
   PostgreSQL + PostGIS (Neon)
```

### Front-end

Aplicação mobile desenvolvida com:

* React Native;
* Expo (SDK 57) e Expo Router;
* TypeScript;
* Expo Secure Store, Expo Location e Expo Image Picker;
* react-native-webview, com Leaflet e OpenStreetMap para o mapa (sem chave de API).

Telas: login, cadastro, recuperação de senha, mapa, nova ocorrência, minhas ocorrências e perfil. O front-end é responsável pela navegação, câmera, localização, mapa, envio das fotos ao Cloudinary e comunicação com a API. O APK Android é gerado com o EAS Build.

As instruções específicas do front-end estão em:

```text
frontend/README.md
```

### Back-end

API REST responsável pelas regras do sistema e pela comunicação entre o aplicativo, o banco de dados e o armazenamento de imagens.

Tecnologias utilizadas:

* Node.js;
* Express;
* PostgreSQL (`pg`);
* dotenv;
* CORS;
* bcrypt;
* jsonwebtoken;
* Docker.

O back-end é responsável por:

* Cadastro, login e autenticação com JWT;
* Consulta e edição do usuário autenticado;
* Registro e gerenciamento de ocorrências;
* Regras de validação, confirmação e encerramento das ocorrências;
* Detecção de duplicidade por proximidade geográfica;
* Recuperação de senha e exclusão de conta;
* Envio de e-mails, por HTTPS, por meio de um relay em Google Apps Script que usa o Gmail do grupo (o plano gratuito do Render bloqueia SMTP). O código está em `docs/apps-script-email.gs`.

A API está publicada no Render, empacotada em Docker. Também pode ser executada localmente com Node.js ou Docker Compose.

As instruções específicas estão em:

```text
backend/README.md
```

### Banco de dados

O projeto utiliza PostgreSQL hospedado no Neon, com a extensão PostGIS para consultas geoespaciais, como verificar se já existe um registro de problema dentro de determinado raio.

As tabelas principais são `usuarios`, `categorias` e `ocorrencias`, além das tabelas de confirmações e de códigos de recuperação de senha. Uma ocorrência passa pelos status ABERTA, EM_VALIDACAO, VALIDADA, ENVIADA_PREFEITURA, EM_ATENDIMENTO, RESOLVIDA, EXPIRADA e DUPLICADA. As categorias podem ter tempo de expiração.

O esquema base está em `backend/db/schema.sql`, e as evoluções do banco ficam em `backend/db/migration_*.sql`.

## Segurança

* Senhas armazenadas apenas como hash, com bcrypt;
* Sessão mantida com JWT, exigido nas rotas protegidas;
* Token guardado no aparelho com Expo Secure Store;
* Ao redefinir a senha ou excluir a conta, os tokens antigos deixam de valer em todos os aparelhos;
* A recuperação de senha responde igual exista ou não o e-mail, para não revelar quem tem conta, e bloqueia o código após 5 tentativas erradas;
* Dados sensíveis e chaves de serviços mantidos em variáveis de ambiente (dotenv), fora do repositório.

## API

O contrato das rotas da aplicação está documentado em:

```text
API.md
```

Antes de implementar ou consumir uma rota, consulte esse arquivo para verificar método HTTP, endereço, dados enviados, autenticação necessária, formato da resposta e possíveis erros. O front-end e o back-end seguem o mesmo contrato.

## Serviços externos

* Neon: banco PostgreSQL;
* Render: hospedagem da API;
* Cloudinary: armazenamento das imagens (upload direto do aplicativo);
* Google Apps Script: relay de e-mail para a recuperação de senha;
* OpenStreetMap e Leaflet: mapa do aplicativo;
* EAS Build (Expo): geração do APK;
* Firebase App Distribution: distribuição da versão de teste.

## Metodologia e processo

O desenvolvimento foi incremental. A primeira entrega foi o fluxo de autenticação (cadastro, login e edição de perfil), seguida pelo registro de ocorrências, mapa, validação coletiva, detecção de duplicidades e, por fim, publicação em nuvem e distribuição a testadores.

* Prototipação das telas no Figma antes da implementação;
* Modelo de Negócio Canvas, com cidadãos (B2C) e órgãos públicos (B2G) como segmentos de cliente;
* Análise de sistemas similares, como Resolve Aí Prefeitura e Better City;
* Análise de Pontos de Função (IFPUG) para estimar o tamanho funcional;
* Trello para organização das tarefas;
* Git e GitHub, com revisão do código por Pull Requests.

## Parceria institucional

Foi formalizada uma carta de aceite com a Associação de Moradores do Município de Valparaíso-GO, documentando o interesse institucional na proposta e servindo como validação externa do projeto junto à comunidade.

## Testes

A pasta `tests/` reúne a documentação de testes do projeto: o plano de testes, os casos de teste com resultados esperados e o roteiro de execução (`roteiro-de-testes.md`). Os testes manuais foram feitos em aparelho físico Android.

## Resultados

* Aplicativo funcional nas três camadas, em execução em nuvem;
* Testes em aparelho físico Android, com GPS real e envio de fotos, inclusive com VPN ativa;
* Primeira rodada de testes com usuários reais pelo Firebase App Distribution: 15 testadores convidados, 4 convites aceitos e 1 download concluído;
* Apresentação final realizada em 24/11/2026, com vídeos de demonstração do app e do ambiente de produção e demonstração ao vivo.

## Demonstração ao vivo

Para demonstrar o aplicativo em um celular Android real espelhado no computador, usamos o [scrcpy](https://github.com/Genymobile/scrcpy):

1. Ative a depuração USB no celular (Opções do desenvolvedor) e conecte-o por cabo.
2. No computador, execute:

```text
scrcpy -d --stay-awake --fullscreen --window-title "Cidade Ativa"
```

Antes de demonstrar, acorde a API abrindo o aplicativo cerca de 10 minutos antes, por causa do tempo de resposta inicial do plano gratuito do Render.

## Próximas etapas

* Ampliar o grupo de testadores e coletar feedback;
* Corrigir os pontos apontados nos testes;
* Migrar a API para um plano que a mantenha sempre ativa.

## Possibilidades futuras

Ideias avaliadas para versões futuras do projeto:

* Sistema de prioridade baseado em confirmações, gravidade e tempo sem solução;
* Histórico das alterações das ocorrências;
* Usuários da população e usuários de prefeituras;
* Gamificação por meio de pontos ou XP;
* Autenticação por meio do gov.br;
* Notificações com Firebase;
* Painel para acompanhamento de ocorrências por órgãos públicos.

## Documentação

Os principais documentos do projeto são:

```text
README.md
API.md
frontend/README.md
backend/README.md
backend/db/schema.sql
```

* `README.md` — visão geral do projeto;
* `API.md` — contrato da API;
* `frontend/README.md` — configuração e desenvolvimento do aplicativo;
* `backend/README.md` — configuração e desenvolvimento da API;
* `backend/db/schema.sql` — estrutura do banco de dados.
