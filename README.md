# Sistema de Agendamento de Aulas

Aplicação full stack para organizar aulas particulares, acompanhar a agenda e consultar os detalhes de cada aula.

## Funcionalidades

- Calendário e listagem de aulas
- Cadastro e gerenciamento de aulas
- Filtros e visualização de detalhes
- API REST para comunicação com o banco de dados

## Tecnologias

- Frontend: React, React Big Calendar, Axios e Framer Motion
- Backend: Node.js, Express e MySQL

## Requisitos

- Node.js e npm
- MySQL 5.7 ou superior

## Como executar

1. Crie o banco de dados usando o script do projeto:

   ```bash
   mysql -u root -p < backend/database.sql
   ```

2. Configure as variáveis de ambiente exigidas pelo backend em um arquivo local `backend/.env`. Não publique credenciais.
3. Inicie a API:

   ```bash
   cd backend
   npm install
   npm run dev
   ```

4. Em outro terminal, inicie o frontend:

   ```bash
   cd frontend
   npm install
   npm start
   ```

O frontend fica disponível em `http://localhost:3000` e a API usa `http://localhost:5000`. Consulte `README-PRIMEIRO.md` e os demais arquivos `.md` para instruções adicionais.