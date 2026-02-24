# 🏆 Projeto Champions API

API REST desenvolvida com **Node.js**, **Express** e **TypeScript** para gerenciamento de jogadores de futebol.

---

## 🚀 Tecnologias utilizadas

- Node.js
- Express
- TypeScript
- tsx
- CORS

---

## 📁 Estrutura do Projeto

```
src
 ├── controllers
 ├── services
 ├── repositories
 ├── models
 ├── routes.ts
 ├── app.ts
 └── server.ts
```

Arquitetura organizada em camadas:
- Controller → Service → Repository → Database (mock em memória)

---

## 📦 Instalação

Clone o repositório:

```bash
git clone <url-do-repositorio>
```

Instale as dependências:

```bash
npm install
```

---

## ▶️ Executando o projeto

Modo desenvolvimento:

```bash
npm run start:dev
```

ou

```bash
npm run start:watch
```

Servidor rodando em:

```
http://localhost:3333
```

---

## 📌 Endpoints disponíveis

### 🔹 Buscar todos os jogadores

```
GET /players
```

---

### 🔹 Buscar jogador por ID

```
GET /players/:id
```

---

### 🔹 Criar novo jogador

```
POST /players
```

Body exemplo:

```json
{
  "id": 20,
  "name": "Novo Jogador",
  "club": "Novo Clube",
  "nationality": "Brasil",
  "position": "Forward",
  "statistics": {
    "Overall": 90,
    "Pace": 88,
    "Shooting": 85,
    "Passing": 82,
    "Dribbling": 87,
    "Defending": 40,
    "Physical": 78
  }
}
```

---

### 🔹 Atualizar estatísticas do jogador

```
PUT /players/:id
```

---

### 🔹 Deletar jogador

```
DELETE /players/:id
```

---


## 📚 Conceitos aplicados

- Arquitetura em camadas
- Tipagem forte com TypeScript
- Manipulação de dados em memória
- CRUD completo
- Organização modular
- Separação de responsabilidades

---
