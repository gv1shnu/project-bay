# Project BAY

![Python](https://img.shields.io/badge/python-3.12%2B-3776AB)
![FastAPI](https://img.shields.io/badge/FastAPI-0.128-009688)
![TypeScript](https://img.shields.io/badge/typescript-5-3178C6)
![React](https://img.shields.io/badge/react-18.2-61DAFB)
![Tailwind CSS](https://img.shields.io/badge/tailwind%20css-3-06B6D4)
![PostgreSQL](https://img.shields.io/badge/postgres-16-4169E1)
![AI checks](https://img.shields.io/badge/AI%20checks-LangGraph%20%2B%20Groq-1C3C3C)

**Project BAY** (called Bay in the app) is a social platform where users stake personal commitments against friends using a virtual points system. Prove your discipline, challenge your friends, and track your wins.

Points are virtual and have no monetary value — this is a motivation game, not a betting or money app.

**Try it:** [vishnugandarapu.in/project-bay](https://www.vishnugandarapu.in/project-bay/) (free hosting, so the first load can take about a minute)

## Demo v1

<table>
  <tr>
    <td align="center" width="70%">
      <img src="./images/screenshot-desktop.png" alt="Desktop View" width="100%">
      <br>Desktop View
    </td>
    <td align="center" width="30%">
      <img src="./images/screenshot-mobile.png" alt="Mobile View" width="100%">
      <br>Mobile View
    </td>
  </tr>
</table>

---

## How it works

1. **Create** — You post a personal commitment ("I will run 5km today"), stake some points, and set the deadline and proof criteria.
2. **Challenge** — People who follow you stake points betting you *won't* follow through. Their stakes join the pot. (You can only challenge people you follow.)
3. **Prove** — Before the deadline you upload proof (photo/video + comment).
4. **Verify** — Challengers review the proof:
   - All approve → you win the whole pot.
   - Anyone flags it → it goes to the Tribunal.
5. **Tribunal** — Neutral users act as a jury; the first side to 3 votes decides it. The winning side pays a small court fee to the jurors who called it right.

New users start with 10 points. If a review stalls, the creator wins automatically — funds are never trapped.

## Features

- **Personal Commitments** — Set measurable goals (e.g., "Run 5k", "Read 30 pages")
- **Follow graph** — Follow people to see their activity and challenge them; you can only challenge those you follow
- **Social Challenges** — Followers stake points that you *won't* follow through
- **Proof + Verification** — Upload proof; challengers review, disputes go to a public jury
- **Proportional Payouts** — Challengers win a share of the pot in proportion to their stake
- **AI Moderation** — Bets are checked to be personal, actionable, and safe (not predictions or abuse)
- **Star System** — Community-curated feed sorted by popularity
- **Admin Dashboard** — View all users and bets for platform management
- **User Profiles** — Track wins, losses, and active challenges

## Tech Stack

```
Frontend: React, TypeScript, Vite, Tailwind CSS
Backend:  FastAPI, SQLAlchemy, Pydantic
Database: PostgreSQL (via Docker)
Auth:     JWT (OAuth2 password flow)
```

---

## Getting Started

### Prerequisites
- Docker & Docker Compose
- Node.js v18+
- Python 3.12+

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/gv1shnu/project-bay.git
   cd project-bay
   ```

2. **Backend** (Mac/Linux)
   ```bash
   cd backend
   python3.12 -m venv venv
   source venv/bin/activate          # Windows: venv\Scripts\activate
   pip install -r requirements-dev.txt -r requirements.txt
   cp .env.example .env              # then fill in the values
   docker compose up -d
   uvicorn app.main:app --reload
   ```
   A [Groq API key](https://console.groq.com/keys) is needed only for the AI check on new bets. Without a valid one, the app runs but new bets are not checked.

3. **Frontend** (in a second terminal, from the repository root)
   ```bash
   cd frontend
   cp .env.example .env
   npm install
   npm run dev
   ```

Run the tests with `python -m pytest` inside `backend/`. For production, use `gunicorn -k uvicorn.workers.UvicornWorker -w 4 app.main:app`, set your own `SECRET_KEY` and `ADMIN_PASSPHRASE`, and build the frontend with `npm run build`.

### Demo data

On first run the backend auto-populates an empty database with demo users and
bets across every state (active, under review, disputed, won, lost, cancelled)
so the app looks alive immediately. Log in with any demo account —
`alex`, `bella`, `chris`, `dana`, `evan`, `fiona`, `gina`, `hugo` — password
`demo1234`.

Seed manually or reset:

```bash
cd backend
python -m app.seed            # seed only if the DB is empty
python -m app.seed --reset    # wipe everything, then reseed
```

Set `SEED_DEMO_DATA=false` to disable auto-seeding (recommended in production).

---

## License

Distributed under the MIT License. See `LICENSE` for more information.

## Disclaimer

Points are virtual and carry no real-world or monetary value.
