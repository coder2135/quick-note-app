# Quick Note Application

A single-page notes app: a Flask backend stores notes in SQLite, and a plain
HTML/JS frontend sends notes to it and displays them.

## How it works (the request-response flow)

1. You type a note and click **Save Note**.
2. The browser sends a `POST /notes` request (JSON body) to the Flask backend.
3. Flask inserts the note into a SQLite database (`notes.db`, created automatically).
4. The frontend then sends a `GET /notes` request, and Flask returns all saved
   notes as JSON.
5. JavaScript renders the list on the page — no page reload needed.

## Setup

```bash
cd quick-note-app
pip install -r requirements.txt
python app.py
```

Then open **http://127.0.0.1:5000** in your browser.

## Endpoints

| Method | Route          | Purpose                     |
|--------|----------------|------------------------------|
| GET    | `/`            | Serves the frontend page     |
| GET    | `/notes`       | Returns all notes as JSON    |
| POST   | `/notes`       | Saves a new note (`{"content": "..."}`) |
| DELETE | `/notes/<id>`  | Deletes a note by id         |

## Files

- `app.py` — Flask backend + SQLite logic
- `templates/index.html` — frontend (HTML + CSS + JS, no framework needed)
- `notes.db` — created automatically on first run (not included)

## Ideas to extend this (good for a follow-up task)

- Add note editing (`PUT /notes/<id>`)
- Add timestanps shown as "2 minutes ago" instead of raw date
- Add tags/categories per note
- Switch SQLite → PostgreSQL to practice a "real" database setup
