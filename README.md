# INCLUA – API de IA (FastAPI)

API simples para classificação de texto (demonstração).

## Rodando localmente
```bash
python -m venv .venv && source .venv/bin/activate  # no Windows: .venv\Scripts\activate
pip install -r requirements.txt
uvicorn app:app --host 0.0.0.0 --port 8000
```

## Teste rápido
- `GET http://localhost:8000/predict?text=serviço%20público%20inclusivo`

## Integração com WordPress
- Configure o plugin `INCLUA – Demo` com URL base `http://localhost:8000/` e use o shortcode.

## Observações
- Modelo treinado com base de exemplos mínimos apenas para demonstração.

## Licença
MIT
