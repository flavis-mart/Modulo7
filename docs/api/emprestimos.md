# API — Empréstimos

Base URL: `http://localhost:5000/api`

---

## GET /emprestimos

Lista todos os empréstimos ativos.

**Resposta 200:**
```json
[
  {
    "id": 1,
    "usuario_id": 1,
    "livro_id": 1,
    "data_emprestimo": "2026-06-01",
    "data_devolucao_prevista": "2026-06-15",
    "devolvido": false
  }
]
```

---

## POST /emprestimos

Registra um novo empréstimo.

**Corpo da requisição:**
```json
{
  "usuario_id": 1,
  "livro_id": 1
}
```

**Resposta 201:**
```json
{
  "id": 1,
  "usuario_id": 1,
  "livro_id": 1,
  "data_emprestimo": "2026-06-10",
  "data_devolucao_prevista": "2026-06-24",
  "devolvido": false
}
```

**Resposta 400:**
```json
{ "erro": "Livro indisponível para empréstimo" }
```

---

## PUT /emprestimos/{id}/devolver

Registra a devolução de um livro.

**Resposta 200:**
```json
{
  "id": 1,
  "devolvido": true,
  "data_devolucao_real": "2026-06-20",
  "multa": 0.00
}
```