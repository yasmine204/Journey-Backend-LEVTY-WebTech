# Etapa 1 – Explorando as Raízes do Back-End

## Objetivo
Compreender a troca de informações entre cliente e servidor, criar a primeira aplicação com Node.js e Express, entregar páginas HTML diretamente pelo servidor, processar formulários e criar uma rota de API simulada.

## Tecnologias
- Node.js
- Express
- HTML
- CSS
- Git & GitHub

## Destaques
- Servidor estático
- Roteamento básico
- Processamento de dados
- Resposta com JSON

## Implementações Realizadas
Foi desenvolvido o protótipo de um cardápio digital para a hamburgueria fictícia **"DevBurger"**.

- Criação da rota raiz `/` para exibir a página principal (`index.html`), com o cardápio e formulário de sugestões.  
- Implementação da rota `/sugestao`, recebendo dados via **query string** e exibindo uma mensagem de agradecimento personalizada.  
- Implementação da rota `/contato` (GET), exibindo a página com formulário de contato.  
- Implementação da rota `/contato` (POST), recebendo os dados do formulário e retornando uma página de agradecimento com as informações enviadas.  
- Implementação da rota `/api/lanches`, retornando uma lista de lanches em formato JSON.  

## Observações
- O envio de sugestões foi realizado via **query string** (`/sugestao?nome=...&ingredientes=...`).  
- O envio de contato foi implementado com método **POST** e seguiu o padrão **PRG (Post/Redirect/Get)**, redirecionando para uma página de confirmação.  
- Não houve persistência de dados no servidor; todas as informações foram processadas em memória.  
- O layout e a estilização foram definidos aplicando boas práticas de formulários com `<label>` e IDs para acessibilidade.  
 
## Como Rodar
2. Inicie o servidor:
```bash
npm run dev
```