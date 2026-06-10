# Configuração

## Variáveis de ambiente

Crie um arquivo `.env` na raiz do projeto com as seguintes variáveis:

```
DATABASE_URL=sqlite:///biblioteca.db
SECRET_KEY=sua-chave-secreta-aqui
DEBUG=True
PORT=5000
```

## Banco de dados

Para criar as tabelas iniciais, execute:

```bash
python manage.py db init
python manage.py db migrate
python manage.py db upgrade
```

## Configurações opcionais

| Variável       | Padrão  | Descrição                        |
|----------------|---------|----------------------------------|
| MAX_EMPRESTIMOS| 3       | Máximo de livros por usuário     |
| PRAZO_DIAS     | 14      | Dias para devolução              |
| MULTA_DIA      | 0.50    | Multa por dia de atraso (R$)     |