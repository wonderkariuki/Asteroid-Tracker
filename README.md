# Asteroid Tracker

An interactive 3D map of the solar system that shows all known near-Earth asteroids in their real orbits, using NASA/JPL data.

Potentially hazardous asteroids show in red, the rest in blue. Zoom from the whole solar system down to Earth, search any asteroid by name, see its orbit and live distance from Earth, and replay its close approaches at any speed, forwards or backwards.

## Features

- **The whole near-Earth population, at true scale.** Sun, planets, Moon and every near-Earth asteroid, with positions computed from orbital elements.
- **Time control.** Run time from real-time up to a year per second or jump to any date (UTC).
- **Search and filters.** Find any asteroid by name. Filter by hazard, orbit class and size.
- **Asteroid details.** Diameter , closest orbit distance to Earth (MOID), orbit, rotation period, and close approaches between 1950 and 2150.
- **Watch a flyby.** Jump to a close approach and see the asteroid pass Earth. During a "WATCH", the position comes from JPL Horizons' precise path, which includes Earth's gravity, so distances match JPL's official numbers.
- **Upcoming flybys.** Every asteroid passing within 0.05 AU of Earth in the next 7, 30 or 60 days.
- **Inspect.** A close-up 3D model that spins at the asteroid's real rotation rate, lit from the Sun's real direction, with a scale bar and a size comparison with real objects such as buidlings and mountains. The shape is an illustration generated from the asteroid's ID, not its real shape.
- **Works on phones**, with touch and pinch-to-zoom.

## Controls

| Input | Action |
|---|---|
| Click a name or dot | Select it and turn to face it |
| `G` or **Fly there** | Fly to the selected object |
| Mouse wheel, pinch, `+` / `−` | Zoom (`Shift` = faster) |
| `L` / `J` | Time faster / slower (slowing past paused reverses time) |
| `K` | Stop time |
| **Watch** | Jump to a close approach and watch it pass Earth |
| **Inspect** | Open the 3D close-up; `Esc` closes it |

## Running it locally

The local version uses a FastAPI server (`main.py`) and PostgreSQL. These steps are for Linux.

**Requirements:** Python 3 and PostgreSQL. On Ubuntu:

```
sudo apt install postgresql python3-venv
```

You may also need to give the `postgres` database user a password.

### 1. Create the database

```
psql -h 127.0.0.1 -U postgres -f asteroid_tracker.sql
psql -h 127.0.0.1 -U postgres -d asteroid_tracker -f schema.sql
```

### 2. Install the Python packages

```
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
```

### 3. Load the asteroids from JPL

This takes a few minutes.

```
export DB_PASSWORD=your-password
.venv/bin/python ingest.py
```

To load a saved download instead of calling JPL, use `--from-file sbdb_query2.json`. That file is a small sample (2,000 asteroids, without size or spectral data), useful for testing. Add `--limit N` to fetch only the first N asteroids.

### 4. Start the site

In a terminal with `DB_PASSWORD` set:

```
.venv/bin/python -m uvicorn main:app --port 8000 --reload
```

Open **http://127.0.0.1:8000** and keep the terminal open while you use the site.

> Opening `index.html` straight from the folder won't work; browsers block the page's scripts there. Use the address above, or VS Code's Live Server (port 5500) with `main.py` running.

### Database settings

Set through environment variables:

| Variable | Default |
|---|---|
| `DB_HOST` | `127.0.0.1` |
| `DB_PORT` | `5432` |
| `DB_NAME` | `asteroid_tracker` |
| `DB_USER` | `postgres` |
| `DB_PASSWORD` | *(empty)* |

### Keeping data fresh

Run `ingest.py` again whenever you want the latest asteroids and orbits. It's safe to re-run: it updates existing records and keeps older orbit versions.

## Online version (Vercel)

The hosted site runs without `main.py` or PostgreSQL. On each deployment, `vercel.py` downloads the latest data from JPL into static files and publishes them with the page. The page switches to these files when `data/meta.json` exists.

Precise JPL paths are pre-built only for upcoming flybys and for Apophis in 2029. Other passes use the page's own orbit estimate.


## Project files

| File | Purpose |
|---|---|
| `index.html` | Page layout: panels, buttons, search box, time bar |
| `app.js` | The app (three.js): orbit maths, 3D scene, search, controls |
| `style.css` | Styling, including the phone layout |
| `main.py` | FastAPI backend: serves the page and the asteroid data |
| `ingest.py` | Loads near-Earth asteroids from JPL into PostgreSQL |
| `schema.sql` | Creates the database tables |
| `asteroid_tracker.sql` | Creates the `asteroid_tracker` database |
| `images/` | Earth and Moon textures |
| `vendor/three/` | three.js 0.160.0 (MIT license), bundled with the site |
| `sbdb_query2.json` | Sample JPL download for `--from-file` |

## Data sources

All data comes from NASA's Jet Propulsion Laboratory:

- **Asteroids and orbits:** [JPL Small-Body Database](https://ssd-api.jpl.nasa.gov/doc/sbdb_query.html)
- **Close approaches and flybys:** [JPL CNEOS close-approach data](https://ssd-api.jpl.nasa.gov/doc/cad.html)
- **Precise paths during close approaches:** [JPL Horizons](https://ssd-api.jpl.nasa.gov/doc/horizons.html)
```
