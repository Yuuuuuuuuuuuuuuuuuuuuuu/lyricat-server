# LyricAT Server

Servidor Node.js de letras sincronizadas e controle remoto do LyricAT. O app Android envia os dados de reprodução, e o aparelho ESP32 consulta o servidor para acompanhar a música.

## Teste isolado

1. Use Node.js 22 ou posterior e um PostgreSQL de teste com TLS. O servidor cria e altera tabelas e índices. Use uma conta do banco restrita ao ambiente de teste.
2. Copie `.env.example` para `.env` localmente. Preencha os campos DB_* com os valores do seu provedor, inclusive a porta correta. O padrão é 5432. Se a autoridade certificadora for privada, configure NODE_EXTRA_CA_CERTS no ambiente antes de iniciar o Node. Mantenha a verificação TLS ativa.
3. Em LYRICAT_PROJECT_URL informe apenas o link público do projeto, sem tokens. O cliente identifica o projeto nas requisições externas. Use segredos distintos para LYRICAT_SECRET_TOKEN (administração) e LYRICAT_REGISTER_KEY (cadastro). GEMINI_API_KEY é opcional. O exemplo desativa a autenticação legada por token compartilhado. Confira a compatibilidade dos aparelhos.
4. Execute `npm install` e `node --env-file=.env server.js`. Em hospedagem com variáveis injetadas diretamente, use `npm start`.
5. Confira os logs do banco. A resposta de `curl -fsS http://localhost:3000/health` confirma apenas que o HTTP responde.

## Privacidade

Não publique o arquivo .env, logs, dados de pareamento ou informações dos aparelhos.

## English setup

LyricAT Server caches synchronized lyrics in PostgreSQL and relays playback information and controls between an Android companion and an ESP32 display.

Use Node.js 22 or later and an isolated PostgreSQL database with TLS. Startup can create and alter tables. Copy `.env.example` to `.env`, set the database connection details, a public project URL and separate admin and registration secrets. Set `NODE_EXTRA_CA_CERTS` before starting Node if your database uses a private certificate authority. Gemini is optional.

Run `npm install` and then `node --env-file=.env server.js`. Check the database logs separately. The `/health` endpoint only confirms that HTTP responds.

## Licença

[MIT](LICENSE) para o código deste servidor.
