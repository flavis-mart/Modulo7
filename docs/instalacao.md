# Instalação

## Requisitos do sistema

- Python 3.10 ou superior
- pip 23+
- Git 2.30+
- Windows 10+, Ubuntu 20.04+ ou macOS 12+

## Instalação no Linux e macOS

```bash
git clone https://github.com/seu-usuario/sistema-inventario.git
cd sistema-inventario
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
python app.py
```

## Instalação no Windows

```bash
git clone https://github.com/seu-usuario/sistema-inventario.git
cd sistema-inventario
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
copy .env.example .env
python app.py
```

## Verificar se funcionou

Acesse `http://localhost:5000/health` no navegador.
A resposta esperada é:

```json
{ "status": "ok", "versao": "1.0.0" }
```