## Subir o banco com Docker

Certifique-se de possuir o Docker instalado e configurado em sua máquina.

Entre no diretório do seu projeto pelo terminal e rode o seguinte comando:
```bash
docker compose up
```

O terminal em que o Docker está rodando deve permanecer aberto, já que ele fica ocupado pelo processo.

Verifique se o container está rodando com:
```bash
docker ps
```

## Executar migrations

Com o banco rodando, aplique as migrations:
```bash
npx knex migrate:latest
```

Acesse o banco de dados para verificar se as tabelas foram criadas: 
```bash
docker exec -it postgres_policia psql -U postgres -d policia_db
```

## Rodar seeds

Para popular o banco com dados iniciais, rode:
```bash
npx knex seed:run
```

## Autenticação
### Registrar usuário

Endpoint: POST /auth/register
Exemplo:
```bash
{
  "nome": "Maria Silva",
  "email": "maria@email.com",
  "senha": "SenhaForte@123"
}
```

### Login 

Endpoint: POST /auth/login
Exemplo:
```bash
{
  "email": "maria@email.com",
  "senha": "SenhaForte@123"
}
```

Resposta esperada:
```bash
{
  "access_token": "token_aqui"
}

```

### Fluxo de Autenticação Esperado

1. Usuário se registra via POST /auth/register.
2. Faz login via POST /auth/login e recebe o access_token.
3. Envia o token no header Authorization para acessar rotas protegidas (/agentes e /casos).
4. Pode realizar logout com POST /auth/logout.