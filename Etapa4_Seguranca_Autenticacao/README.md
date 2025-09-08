# Etapa 4 – Segurança, Autenticação e API Completa

## Objetivo
Implementar autenticação com bcrypt e JWT, proteger rotas com middlewares e integrar todos os aprendizados em uma aplicação funcional e segura.

## Tecnologias
- Node.js
- Express
- JWT
- bcrypt

## Destaques
- Hashing de senhas
- Autenticação com tokens
- Controle de acesso com middlewares

## Implementações Realizadas
Nesta etapa, a API do Departamento de Polícia foi transformada em uma aplicação **completa e segura**, implementando **autenticação e autorização**. Foram adicionados recursos de cadastro e login de usuários, proteção de rotas com JWT, hashing de senhas com bcrypt e middleware de autenticação para acesso controlado aos recursos.

### 🔹 Tabela de Usuários
Foi criada uma migration para a tabela **usuarios**, com os seguintes campos:
- `id` (auto increment, PK)  
- `nome` (string, obrigatório)  
- `email` (string único, obrigatório)  
- `senha` (string, obrigatória, armazenada hasheada)  

A senha segue regras de validação:
- mínimo 8 caracteres  
- pelo menos 1 letra minúscula, 1 letra maiúscula, 1 número e 1 caractere especial  

### 🔹 Autenticação
- **Registro de Usuário** – `POST /auth/register`  
  - Valida se o email já existe.  
  - Armazena senha hasheada com **bcrypt**.  
  - Retorna status **201 Created**.  

- **Login de Usuário** – `POST /auth/login`  
  - Valida credenciais (email e senha).  
  - Gera **JWT** com tempo de expiração.  
  - Retorna objeto com `access_token`.  

- **Logout de Usuário** – `POST /auth/logout`  
  - Invalida sessão no lado do cliente.  

- **Exclusão de Usuário** – `DELETE /users/:id`  
  - Remove usuário do banco de dados.  

### 🔹 Proteção de Rotas
- Criado `authMiddleware.js`.  
- Middleware verifica **Authorization Header** com formato: Authorization: Bearer <token>
- Valida JWT e adiciona os dados do usuário autenticado em `req.user`.  
- Aplicado às rotas de `/agentes` e `/casos`.  

### 🔹 Documentação
- Atualização do `INSTRUCTIONS.md` com exemplos de:  
- Registro e login de usuários.  
- Envio de JWT no header.  
- Fluxo completo de autenticação.  
- Swagger atualizado para documentar endpoints de autenticação e segurança.  

## Status Codes Implementados
- **200 OK** → login bem-sucedido, updates, consultas.  
- **201 Created** → registro de usuário concluído.  
- **204 No Content** → exclusão de recurso.  
- **400 Bad Request** → email duplicado ou dados inválidos.  
- **401 Unauthorized** → token inválido ou ausente.  

## Segurança
- Segredo JWT armazenado em variável de ambiente no `.env`.

## Como Executar

1. Subir banco PostgreSQL com Docker:  
```bash
docker-compose up -d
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