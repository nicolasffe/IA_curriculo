# Projeto Curriculo

Estrutura inicial separando `frontend` e `backend` para um projeto com React, React Router e MongoDB.

## Estrutura de pastas

```text
projeto-curriculo/
|-- frontend/
|   |-- public/
|   `-- src/
|       |-- assets/
|       |-- components/
|       |-- hooks/
|       |-- layouts/
|       |-- pages/
|       |-- routes/
|       |-- services/
|       |-- styles/
|       `-- utils/
|-- backend/
|   |-- src/
|   |   |-- config/
|   |   |-- controllers/
|   |   |-- database/
|   |   |-- middlewares/
|   |   |-- models/
|   |   |-- routes/
|   |   |-- services/
|   |   `-- utils/
|   `-- tests/
`-- README.md
```

## Comandos iniciais

### 1. Criar o repositório Git

```bash
git init
git add .
git commit -m "chore: estrutura inicial do projeto"
```

### 2. Iniciar o frontend

```bash
cd frontend
npm init -y
npm install react react-dom react-router-dom
npm install -D vite @vitejs/plugin-react
```

### 3. Iniciar o backend

```bash
cd backend
npm init -y
npm install express mongoose cors dotenv
npm install -D nodemon
```

## Observacoes

- `mongoose` faz a conexao com o MongoDB.
- A pasta `routes/` do frontend fica reservada para a configuracao do React Router.
- Como voce pediu apenas a estrutura, os arquivos base como `index.html`, `src/main.jsx`, `src/App.jsx`, `src/server.js` e conexao com Mongo ainda nao foram criados.
- Se `pouter.js` for uma biblioteca especifica que voce realmente quer usar, me fala o pacote exato e eu ajusto os comandos.
