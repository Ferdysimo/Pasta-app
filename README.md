# Pastasciutta

Gestionale web per la gestione operativa di piu locali: cassa, ordini live,
bollettazione, magazzino, richieste merce, report giornalieri, fatture e
diagnostica.

## Struttura

- `backend/`: API FastAPI, servizi applicativi, router e script operativi.
- `frontend/`: applicazione React.
- `docker/`: configurazione Docker locale.
- `scripts/`: utility di avvio e manutenzione.

## Configurazione

Il backend richiede un file `.env` locale non versionato con almeno:

```dotenv
MONGO_URL=mongodb://localhost:27017
DB_NAME=pastasciutta
JWT_SECRET=change-me-with-a-long-random-secret
APP_ENV=development
```

Il frontend usa `REACT_APP_BACKEND_URL` nel proprio `.env` locale, ad esempio:

```dotenv
REACT_APP_BACKEND_URL=http://localhost:8001
REACT_APP_REPORT_PIN=change-me
```

## Avvio sviluppo

Backend:

```bash
cd backend
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
uvicorn server:app --host 0.0.0.0 --port 8001 --reload
```

Frontend:

```bash
cd frontend
yarn install
yarn start
```

## Note sicurezza

Non committare file `.env`, credenziali, dump database o upload runtime. Le foto
e gli allegati caricati dall'app devono stare in una directory runtime esclusa
dal repository.
