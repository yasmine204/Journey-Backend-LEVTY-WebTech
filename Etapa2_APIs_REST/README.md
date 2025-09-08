# Etapa 2 – Primeiras APIs REST & Armazenamento em Memória

## Objetivo
Criar uma API REST completa, entender padrões REST, estruturar rotas e métodos (GET, POST, PUT, DELETE), lidar com dados em memória, validar entradas e documentar a API com Swagger.

## Tecnologias
- Node.js
- Express
- Insomnia/Postman
- Swagger

## Destaques
- CRUD em memória
- Validação de dados
- Documentação de API

## Implementações Realizadas
Foi desenvolvida uma **API RESTful** para o gerenciamento de agentes e casos policiais fictícios. Nesta etapa, o foco foi implementar rotas seguindo o padrão REST, modularizar a aplicação no padrão MVC (routes → controllers → repositories), aplicar **validações**, tratamento de erros e armazenar os dados em memória por meio de arrays.

- Estruturação da API:  
  - **Routes**: definição das rotas de agentes e casos.  
  - **Controllers**: responsáveis pela lógica de negócio.  
  - **Repositories**: responsáveis pelo acesso e manipulação dos arrays de dados.  
- Criação de endpoints para gerenciamento de **casos policiais**:  
  - `GET /casos` → lista todos os casos.  
  - `GET /casos/:id` → retorna detalhes de um caso específico.  
  - `POST /casos` → cria um novo caso.  
  - `PUT /casos/:id` → atualiza um caso por completo.  
  - `PATCH /casos/:id` → atualiza parcialmente.  
  - `DELETE /casos/:id` → remove um caso.  
- Criação de endpoints para gerenciamento de **agentes policiais**:  
  - `GET /agentes` → lista todos os agentes.  
  - `GET /agentes/:id` → retorna um agente específico.  
  - `POST /agentes` → cadastra um novo agente.  
  - `PUT /agentes/:id` → atualiza por completo.  
  - `PATCH /agentes/:id` → atualiza parcialmente.  
  - `DELETE /agentes/:id` → remove um agente.  
- Implementação de **validações**:  
  - Status de caso pode ser apenas `"aberto"` ou `"solucionado"`.  
  - Datas de incorporação de agentes devem seguir o formato `YYYY-MM-DD`.  
  - IDs inexistentes retornam **404**.  
  - Dados mal formatados retornam **400**.  
- Implementação de **tratamento de erros centralizado** na pasta `utils/`.  
- Documentação da API com **Swagger**, disponível no endpoint `/docs`.  

## Endpoints Extras Implementados (Bônus)
- `GET /casos?agente_id=uuid` → lista casos de um agente específico.  
- `GET /casos/:caso_id/agente` → retorna os dados completos do agente responsável por um caso.  
- `GET /casos?status=aberto` → lista todos os casos em aberto.  
- `GET /casos/search?q=termo` → pesquisa full-text no título e descrição.  
- `GET /agentes?cargo=delegado` → lista agentes filtrados pelo cargo.  
- `GET /agentes?sort=dataDeIncorporacao` → lista agentes ordenados por data de incorporação.  

## Status Codes Utilizados
- **200 OK** → requisições GET, PUT e PATCH bem-sucedidas.  
- **201 Created** → recurso criado com sucesso (POST).  
- **204 No Content** → exclusão de recurso (DELETE).  
- **400 Bad Request** → dados inválidos.  
- **404 Not Found** → recurso inexistente.  
- **500 Internal Server Error** → erro inesperado no servidor.  

## Como Executar
2. Inicie o servidor:
```bash
npm run start
```