# Etapa 3 – Persistência de Dados com Banco de Dados

## Objetivo
Conectar a aplicação a um banco de dados PostgreSQL usando Knex.js, aplicar migrations e seeds para organizar, versionar e popular o banco de dados.

## Tecnologias
- Node.js
- Express
- PostgreSQL
- Knex.js
- Docker

## Destaques
- Banco de dados relacional
- Versionamento com migrations
- Dados iniciais com seeds

## Implementações Realizadas
Nesta etapa, a API do Departamento de Polícia foi **refatorada** para deixar de utilizar arrays em memória e passar a armazenar os dados em um **banco de dados PostgreSQL**.  
Para isso, foi utilizado o **Knex.js** como Query Builder, junto com **migrations** para versionamento do esquema do banco e **seeds** para popular dados iniciais.

### 🔹 Banco de Dados com Docker
- Configuração de um container PostgreSQL via `docker-compose.yml`.  
- Variáveis sensíveis armazenadas no arquivo `.env`.

### 🔹 Configuração do Knex.js
- Criação do arquivo `knexfile.js` com ambientes **development** e **ci**.  
- Arquivo `db/db.js` criado para exportar a instância configurada do Knex.  

### 🔹 Migrations
Foram criadas e aplicadas migrations para gerar as tabelas:
- **agentes**  
- id (auto increment, PK)  
- nome (string)  
- dataDeIncorporacao (date)  
- cargo (string)  

- **casos**  
- id (auto increment, PK)  
- titulo (string)  
- descricao (string)  
- status (string: "aberto" ou "solucionado")  
- agente_id (FK → agentes.id)  

### 🔹 Seeds
Seeds foram criadas para inserir dados iniciais:  
- 2 agentes cadastrados.  
- 2 casos vinculados a agentes diferentes.  

### 🔹 Repositories
- Arrays foram substituídos por consultas SQL com Knex (`select`, `insert`, `update`, `delete`).  
- Cada repository passou a interagir diretamente com o banco de dados.  

### 🔹 Rotas e Controladores
- Mantidos conforme a **Etapa 2**, mas agora integrados ao PostgreSQL.  
- Todas as validações, tratamentos de erro e regras de negócio foram preservadas.  

### 🔹 Documentação
- Criado o arquivo `INSTRUCTIONS.md` com instruções claras sobre:  
- Subir o banco com Docker.  
- Executar migrations.  
- Rodar seeds.  
- API documentada no Swagger, disponível no endpoint `/docs`.  

## Status Codes Mantidos
- **200 OK** → consultas, updates e partial updates.  
- **201 Created** → criação de novos registros.  
- **204 No Content** → exclusão de recursos.  
- **400 Bad Request** → dados inválidos.  
- **404 Not Found** → recurso inexistente. 
- **500 Internal Server Error** → erro inesperado no servidor.  

## Como Executar
1. Subir o container PostgreSQL:  
```bash
docker compose up -d
```
2. Executar migrations:  
```bash
npx knex migrate:latest
```
3. Rodar seeds:  
```bash
npx knex seed:run
```
4. Iniciar servidor:  
```bash
npm run start
```