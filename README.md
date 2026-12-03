# Top 10 Movies

A **Flask** web app for my personal movie ranking. New movies are found through **The Movie Database (TMDB) API**, saved in **SQLite** and ranked automatically by rating.

## Features

- Search for a movie by title (TMDB API) and choose the right one from the results
- Poster, year and description are loaded automatically
- Edit rating and review with Flask-WTF forms
- Delete movies
- Ranking is recalculated after every change

## Tech stack

Python, Flask, Flask-SQLAlchemy, SQLite, Flask-WTF, Bootstrap, Requests, TMDB API

## Setup

```bash
git clone <repo-url>
cd <repo-folder>
python -m venv venv
venv\Scripts\activate        # Windows
# source venv/bin/activate   # macOS / Linux
pip install -r requirements.txt
```

Copy `.env.example` to `.env` and fill in your own values. The `.env` file is ignored by Git, so no keys or passwords end up on GitHub.

Run:

```bash
python main.py
# open http://127.0.0.1:5000
```

## Kurzbeschreibung (Deutsch)

Webanwendung mit Flask für eine persönliche Film-Rangliste. Filme werden über die TMDB-API gesucht, in einer SQLite-Datenbank gespeichert und nach Bewertung sortiert. Schwerpunkte: Datenbank-CRUD, Formulare und die Arbeit mit einer externen API.

---

Built as part of the Udemy course *100 Days of Code: The Complete Python Pro Bootcamp*.
