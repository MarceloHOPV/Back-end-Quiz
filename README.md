# Back-end Quiz

Back-end de um jogo de quiz: uma API em FastAPI que guarda perguntas e alternativas num banco PostgreSQL usando SQLAlchemy.

## Rotas

| Método | Rota | O que faz |
|---|---|---|
| `POST` | `/questions/` | Cria uma pergunta com as alternativas (e qual delas é a certa) |
| `GET` | `/questions/{question_id}` | Busca uma pergunta |
| `GET` | `/choices/{question_id}` | Lista as alternativas de uma pergunta |

Exemplo de corpo para criar uma pergunta:

```json
{
  "question_text": "Qual linguagem roda no navegador?",
  "choices": [
    { "choice_text": "JavaScript", "is_correct": true },
    { "choice_text": "C", "is_correct": false }
  ]
}
```

## Como rodar

```bash
python -m venv env
env\Scripts\activate            # Linux/Mac: source env/bin/activate
pip install -r requirements.txt

# Banco PostgreSQL chamado QuizApplication
$env:DATABASE_URL = "postgresql://postgres:SUA_SENHA@localhost:5432/QuizApplication"   # Linux/Mac: export DATABASE_URL=...

uvicorn main:app --reload
```

A documentação interativa fica em `http://localhost:8000/docs`. As tabelas são criadas na primeira execução.
