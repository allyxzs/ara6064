# Urban Water & Floods Guide · ARA 6064

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara6064/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara6064/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Urban Water & Floods Guide logo">

**Educational guide to urban flood prevention.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

Educational guide to urban flood prevention. The demo is offline and deterministic: same input, same output, every time.

- Cover drains, gutters, documents, medicines and safe routes topic by topic, in plain language any neighbor can follow before the rainy season.
- Prevention is educational: never cross flooded streets, keep away from fallen wires, and in an emergency call the emergency services and follow Civil Defense guidance.
- Progress is information, not pressure: a slower city week is data for the plan, and real life sets the pace before any deadline.
- Everything stays on this device: export a local JSON backup you control; nothing about your neighbors, your home or you is sent anywhere.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:60640> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Prevention topics to cover in the guide** = `28.0`
- **Topics already covered** = `10.0`
- **Topics added per week** = `2.0`
- **Weeks to finish the guide** = `6.0`

Outputs:

- **Topics still to cover**: `18.0`
- **Needed per week**: `3.0`
- **Projected topics covered**: `22.0`
- **Guide progress (%)**: `35.71`

```console
$ ./bin/ara6064 demo
Urban Water & Floods Guide
{"agent": "ara6064", "name": "Urban Water & Floods Guide", "inputs": [28.0, 10.0, 2.0, 6.0], "result": [18.0, 3.0, 22.0, 35.71]}
$ ./bin/ara6064 calculate 28.0 10.0 2.0 6.0 1
```

![Headline figure by pace](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara6064","port":60640}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your neighbors, home and notes never leave this machine; export and import are local JSON files you control.

## Honest limits

Educational, local-first tool: no accounts, no tracking, nothing leaves this device; no data about neighbors or your home is sent anywhere. It does not replace a qualified professional or emergency services and gives no personalized health or safety recommendation. Health and emergencies are educational only: in an emergency, call the emergency services. It does not replace Civil Defense or emergency services: in a flood, follow official guidance and never cross flooded streets. Prevention is educational: never cross flooded streets, keep away from fallen wires, and in an emergency call the emergency services and follow Civil Defense guidance.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math with a hand-checked case, pace factor, validation, educational limits in the three languages, local export/import, trilingual page, accessibility example - skip link, visible focus, aria-live, reduced motion, alt text - linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (60xx · Neighborhood, City & Urban Life).
