# Guia de Desenvolvimento
## Estrutura de Pastas

------------------------------------

├── prisma/ # Migrations, seeds e schema do Prisma
├── src/
│ ├── controllers/ # Controllers HTTP
│ ├── services/ # Lógica de negócio
│ ├── middlewares/ # Middlewares Express
│ ├── routes/ # Definições de rotas
│ ├── utils/ # Helpers e utilitários
│ └── config/ # Configuração de ambiente, email, etc.

--------------------------------

## Convenções

- Nomes de arquivos em kebab-case.
- Classes e serviços com PascalCase.
- Código documentado com comentários relevantes.
- Uso de `async/await`.

## Rodando os testes

```bash
yarn test

------------------------------------------

Comandos Úteis

yarn dev                 # Roda o servidor em modo dev
yarn prisma migrate dev  # Aplica migrações
yarn prisma db seed      # Executa seed
yarn swagger             # Gera documentação Swagger


-------------------------------------------



