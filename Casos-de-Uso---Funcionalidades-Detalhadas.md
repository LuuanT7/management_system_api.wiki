# Casos de Uso / Funcionalidades Detalhadas

## 1. Autenticação
- **POST /login**  
  Recebe e-mail e senha, retorna um token JWT.

## 2. Gerenciamento de Usuários
- **GET /api/users**  
  Lista todos os usuários.
- **POST /api/users**  
  Cria um novo usuário.

## 3. Matrículas
- **GET /api/enrollments**  
  Lista matrículas registradas.
- **POST /api/enrollments**  
  Registra uma nova matrícula com validações.

## 4. E-mail
- Integração com `nodemailer` para envio de e-mails automáticos usando templates do Handlebars (ex: confirmação de matrícula, redefinição de senha).

---

## Regras de Negócio
- Senhas são criptografadas com bcrypt.
- Token de autenticação necessário para acessar rotas protegidas.
- Dados sensíveis são gerenciados por variáveis de ambiente.