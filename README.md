# Ofiuco Positioning System

A real-time celestial tracking system for the **Semillero de Astronomía, Universidad El Bosque** (Bogotá, Colombia). It asks NASA JPL's **Horizons** service where a planet, moon or asteroid is in the sky from your location, shows its azimuth and altitude in a web interface, and sends those coordinates over USB to the microcontroller that drives the group's **altazimuth telescope mount**.

> **Status:** working prototype (January–February 2026). The web app and the serial output are implemented. The mount firmware (Arduino/ESP32) is not in this repository.

---

## How it works

```mermaid
flowchart LR
  UI["React web app<br/>catalog, search, live display"] -- "GET /api/lookup" --> API["FastAPI backend<br/>main.py"]
  API -- "query: target + observer location" --> JPL(["NASA JPL Horizons API"])
  JPL -- "apparent azimuth / elevation" --> API
  API -- "AZ:123.45,ALT:45.67" --> MCU["Mount controller<br/>Arduino / ESP32 over USB serial"]
  MCU --> MOUNT["Altazimuth mount"]
```

1. Pick a body from the catalog (170 objects: the Sun, 8 planets, 5 dwarf planets, 51 moons, 83 asteroids, 10 comets, plus centaurs and trans-Neptunian objects) or type a Horizons ID, and enter the observer's latitude and longitude.
2. The backend asks Horizons for the **apparent azimuth and elevation** at the current time and reads them from the reply.
3. The web app shows the coordinates. In **auto-tracking** mode it refreshes them every 5 seconds.
4. Every new position is also written to the first USB serial device found (`/dev/ttyUSB*` or `/dev/ttyACM*`, 9600 baud) as one ASCII line:

   ```text
   AZ:253.12,ALT:45.67
   ```

---

## Tech stack

| Layer | Technology |
|---|---|
| Frontend | React 19 + Vite 5, Lucide icons |
| Backend | Python 3.10+, FastAPI, Uvicorn, `requests` |
| Hardware link | `pyserial` (optional: if it isn't installed, serial output is turned off) |
| Data source | [NASA JPL Horizons API](https://ssd.jpl.nasa.gov/horizons/) |
| Target platform | Raspberry Pi 3B+/4/5, or any PC |

## Quick start

```bash
# Backend
pip install -r requirements.txt

# Frontend
cd frontend
npm install
```

**Development** (two terminals):

```bash
uvicorn main:app --reload        # API on http://localhost:8000
cd frontend && npm run dev       # UI with hot reload; /api calls go through Vite's proxy to the backend
```

**Production** (one process):

```bash
cd frontend && npm run build && cd ..
python3 main.py                  # serves the built UI and the API on http://localhost:8000
```

### API

`GET /api/lookup?target=499&lat=4.71&lon=-74.07&alt=2.6`

| Parameter | Meaning |
|---|---|
| `target` | Horizons ID or name (e.g. `499` = Mars, `301` = Moon) |
| `lat`, `lon` | Observer position in decimal degrees |
| `alt` | Observer altitude in km (default `0.0`) |

The reply contains `azimuth`, `altitude` and the raw Horizons line. Full details are in [`Documentation/TECHNICAL_DOCS.md`](Documentation/TECHNICAL_DOCS.md).

---

## Repository layout

```
main.py                  FastAPI app: Horizons proxy, reply parser, serial manager, static file server
test_horizons_api.py     Manual check of the Horizons request
requirements.txt         Python dependencies
frontend/
  src/App.jsx            Main screen, search and auto-tracking
  src/api.js             Call to /api/lookup
  src/components/        StarGate, CosmicDisplay, CelestialCatalog, CurrentTime
  src/data/              Celestial body catalog
Documentation/
  TECHNICAL_DOCS.md      Architecture, API and serial protocol
  RASPBERRY_PI_SETUP.md  Running it as a stand-alone appliance with systemd
```

## Running on a Raspberry Pi

[`Documentation/RASPBERRY_PI_SETUP.md`](Documentation/RASPBERRY_PI_SETUP.md) walks through installing it on a Pi, building the frontend and starting it on boot as a `systemd` service. The mount controller is plugged into the Pi over USB.

## Known limitations

- Reading the Horizons reply depends on its text layout. If JPL changes the output format, the parser in `main.py` may need updating.
- Serial output goes one way (PC → mount). The mount does not report its position back.
- CORS is open to all origins for development. Restrict it before exposing the server on a network.

## Credits

Built by **Camilo Herrera** ([@Kurten-rep](https://github.com/Kurten-rep)) for the Semillero de Astronomía, Universidad El Bosque. Ephemeris data courtesy of NASA/JPL-Caltech Solar System Dynamics.
