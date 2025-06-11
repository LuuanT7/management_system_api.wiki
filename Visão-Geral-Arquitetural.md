# Visão Geral Arquitetural

O projeto é uma API REST construída com Node.js, TypeScript e Prisma ORM. Está organizada em uma estrutura modular, utilizando o padrão MVC (Model-View-Controller) e se comunica com um banco de dados PostgreSQL.

## Camadas Principais

- **Controllers**: Gerenciam as requisições e respostas HTTP.
- **Services**: Contêm as regras de negócio.
- **Repositories (Prisma)**: Fazem a interface com o banco de dados.
- **Middlewares**: Validação de autenticação, erros e CORS.
- **Utils**: Funções auxiliares (ex: envio de e-mails com `nodemailer`).

## Tecnologias-Chave

- **Express.js** para roteamento
- **Prisma ORM** para acesso ao banco de dados
- **JWT** para autenticação
- **Docker** para ambiente padronizado
- **Swagger** para documentação da API