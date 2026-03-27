# Gestao-Servicos-API

API REST para gerenciamento de clientes, com operações completas de CRUD (create, read, update, delete).

## Visão
Serviço backend robusto para empresas que precisam controlar clientes e demandas de atendimento, preparado para integração com front-end em React/Vue/Angular.

## Tecnologias
- Node.js 18+
- Express 5
- Sequelize ORM
- MySQL (conector mysql2)
- CORS
- body-parser

## Instalação
1. Clonar repositório:
   ```bash
   git clone <seu-repo-url>
   cd "Projeto final/backend/app"
   ```
2. Instalar dependências:
   ```bash
   npm install
   ```
3. Ajustar conexão com banco (arquivo `./config/env.js`):
   - database
   - username
   - password
   - host
   - dialect

## Execução
- Iniciar servidor:
  ```bash
  npm start
  ```
- A aplicação roda em `http://localhost:8080` e expõe rotas sob `/api`.

> **Atenção**: no arquivo `server.js`, `db.sequelize.sync({ force: true })` apaga e recria tabelas a cada inicialização.

## Rotas
Base: `http://localhost:8080/api`

Endpoints:
- `GET /clientes` - lista todos clientes
- `GET /cliente/:id` - busca cliente por ID
- `POST /cliente` - cria cliente
- `PUT /cliente` - atualiza cliente (id no body)
- `DELETE /cliente/:id` - remove cliente

### Exemplo: criar cliente
```bash
curl -X POST http://localhost:8080/api/cliente \
  -H "Content-Type: application/json" \
  -d '{"nome":"Luciano","idade":42,"email":"luciano@empresa.com"}'
```

### Exemplo: atualizar cliente
```bash
curl -X PUT http://localhost:8080/api/cliente \
  -H "Content-Type: application/json" \
  -d '{"id":1,"nome":"Luciano Silva","idade":43,"email":"luis@empresa.com"}'
```

## Modelagem
`models/cliente.model.js` define o modelo `Cliente` com campos:
- id (integer, primary key, autoincrement)
- nome (string)
- idade (integer)
- email (string)

## Configuração de ambiente
Arquivo `config/env.js` (não versionar credenciais em produção):
```js
const env = {
  database: 'db_backend',
  username: 'root',
  password: '957243',
  host: 'localhost',
  dialect: 'mysql',
};
export default env;
```

## Melhoria sugerida
- migrar para `.env` e `dotenv`
- remover `force: true` de produção
- adicionar validação de request e tratamentos de erro mais claros
- incluir testes unitários e de integração

## Contribuição
1. Abrir issue para sugerir mudança.
2. Criar branch padrão `feature/<descrição>`.
3. Fazer PR com descrição clara e evidência (ex: `curl`/Postman).

## Licença
MIT
