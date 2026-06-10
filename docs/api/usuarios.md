# API — Usuários

Base URL: `http://localhost:5000/api`

---

## GET /usuarios

Lista todos os usuários.

**Resposta 200:**
```json
[
  {
    "id": 1,
    "nome": "Ana Silva",
    "email": "ana@email.com",
    "ativo": true
  }
]
```

---

## POST /usuarios

Cadastra um novo usuário.

**Corpo da requisição:**
```json
{
  "nome": "Carlos Souza",
  "email": "carlos@email.com"
}
```

**Resposta 201:**
```json
{
  "id": 2,
  "nome": "Carlos Souza",
  "email": "carlos@email.com",
  "ativo": true
}
```

---

## PUT /usuarios/{id}

Atualiza dados de um usuário.

**Corpo da requisição:**
```json
{
  "nome": "Carlos Souza Jr.",
  "email": "carlosjr@email.com"
}
```

**Resposta 200:**
```json
{
  "id": 2,
  "nome": "Carlos Souza Jr.",
  "email": "carlosjr@email.com",
  "ativo": true
}
```