# Twenty auf Railway deployen

Damit Twenty nach dem Deploy erreichbar ist (kein 502), müssen folgende Punkte stimmen.

## 1. Build

- **Dockerfile-Pfad:** Im Repo liegt `railway.json` mit `packages/twenty-docker/twenty/Dockerfile`. Railway nutzt diesen Pfad automatisch.
- **Build-Argument (optional):** Für die Frontend-URL beim Build kannst du setzen:
  - `REACT_APP_SERVER_BASE_URL` = deine spätere öffentliche URL (z. B. `https://dein-service.railway.app`).

## 2. Datenbank und Redis

Twenty braucht **PostgreSQL** und **Redis**. Beides als eigene Services in Railway anlegen:

- **PostgreSQL:** Railway → „New“ → „Database“ → „PostgreSQL“. Die Variable `DATABASE_URL` (oder `PG_DATABASE_URL`) wird gesetzt.
- **Redis:** Railway → „New“ → „Database“ → „Redis“. Die Variable `REDIS_URL` wird gesetzt.

Beide Services mit deinem Twenty-Service verknüpfen (gleiches Projekt), damit die Umgebungsvariablen am Twenty-Service ankommen.

## 3. Umgebungsvariablen am Twenty-Service

| Variable | Pflicht | Beschreibung |
|----------|--------|--------------|
| `PG_DATABASE_URL` | Ja | PostgreSQL-URL (von Railway Postgres, z. B. `${{Postgres.DATABASE_URL}}`) |
| `REDIS_URL` | Ja | Redis-URL (von Railway Redis, z. B. `${{Redis.REDIS_URL}}`) |
| `SERVER_URL` | Ja | Öffentliche URL der App, z. B. `https://dein-service.railway.app` |
| `APP_SECRET` | Ja | Geheimer Schlüssel, z. B. `openssl rand -base64 32` |
| `STORAGE_TYPE` | Ja | `local` (Standard) oder `s3` |
| `PORT` | Nein | Wird von Railway gesetzt; der Server lauscht automatisch darauf. |

**Hinweis:** `NODE_PORT` musst du **nicht** setzen. Der Server verwendet automatisch die von Railway gesetzte Variable `PORT`.

## 4. Nach dem Deploy prüfen

- **Logs:** In den Railway-Logs solltest du sehen, dass DB-Migrationen und Start durchlaufen. Fehler bei `psql` oder „connection refused“ deuten auf fehlende/falsche `PG_DATABASE_URL` oder nicht laufende DB hin.
- **Domain:** Unter dem Twenty-Service eine öffentliche Domain erzeugen („Settings“ → „Networking“ → „Generate Domain“).
- **SERVER_URL:** Muss exakt diese Domain (inkl. `https://`) sein, sonst können Redirects und Frontend-API-Calls fehlschlagen.

## 5. Typische 502-Ursachen

1. **Kein Postgres/Redis** → Entrypoint schlägt fehl, Prozess startet nicht.
2. **Falsche/fehlende `PG_DATABASE_URL` oder `REDIS_URL`** → gleicher Effekt.
3. **Port:** Wurde behoben: Der Server lauscht auf `process.env.PORT`, wenn gesetzt (z. B. von Railway).
4. **Falsche `SERVER_URL`** → App läuft, aber Frontend/Redirects können trotzdem Probleme machen; dann 502 oder leere Seite.

Wenn du diese Schritte umsetzt und die Logs keine Startfehler mehr zeigen, sollte Twenty unter der Railway-URL erreichbar sein.
