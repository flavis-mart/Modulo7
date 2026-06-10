# API — Livros

Base URL: `http://localhost:5000/api`

---

## GET /livros

Lista todos os livros cadastrados.

**Resposta 200:**
```json
[
  {
    "id": 1,
    "titulo": "Dom Casmurro",
    "autor": "Machado de Assis",
    "isbn": "978-85-359-0277-5",
    "disponivel": true
  }
]
```

---

## POST /livros

Cadastra um novo livro.

**Corpo da requisição:**
```json
{
  "titulo": "O Cortiço",
  "autor": "Aluísio Azevedo",
  "isbn": "978-85-359-0100-6"
}
```

**Resposta 201:**
```json
{
  "id": 2,
  "titulo": "O Cortiço",
  "autor": "Aluísio Azevedo",
  "isbn": "978-85-359-0100-6",
  "disponivel": true
}
```

---

## GET /livros/{id}

Busca um livro pelo ID.

**Parâmetros:**
- `id` (integer, obrigatório): ID do livro

**Resposta 200:**
```json
{
  "id": 1,
  "titulo": "Dom Casmurro",
  "autor": "Machado de Assis",
  "isbn": "978-85-359-0277-5",
  "disponivel": true
}
```

**Resposta 404:**
```json
{ "erro": "Livro não encontrado" }
```

---

## DELETE /livros/{id}

Remove um livro do sistema.

**Resposta 204:** sem corpo

**Resposta 404:**
```json
{ "erro": "Livro não encontrado" }
```