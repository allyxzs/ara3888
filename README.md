# Meeting Wins Diary · ARA 3888

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="Meeting Wins Diary logo">

**Local diary of barriers and wins in accessible meetings with a timeline.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

Local diary of barriers and wins in accessible meetings with a timeline. The demo is offline and deterministic: same input, same output, every time.

- A barrier recorded with date and place is evidence a team can act on.
- Wins matter in the diary too: they show which adaptations actually worked.
- Your diary stays on this machine: export only what you choose to share.
- Look for repeating barriers: patterns point to the highest-value fix.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:38880> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Diary entries** = `45.0`
- **Barriers recorded** = `10.0`
- **Wins recorded** = `17.0`
- **Days covered** = `30.0`

Outputs:

- **Barrier share of entries (%)**: `22.22`
- **Win share of entries (%)**: `37.78`
- **Entries per day**: `1.5`
- **Net wins minus barriers**: `7.0`

```console
$ ./bin/ara3888 demo
Meeting Wins Diary
{"agent": "ara3888", "name": "Meeting Wins Diary", "inputs": [45.0, 10.0, 17.0, 30.0], "result": [22.22, 37.78, 1.5, 7.0]}
$ ./bin/ara3888 calculate 45.0 10.0 17.0 30.0 3
```

![Headline figure by variant](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3888","port":38880}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your numbers never leave this machine.

## Honest limits

Planning and practice aid, not a professional accessibility audit and not health advice: every number is one you type, the demo is deterministic offline, and no assistive technology, screen reader, captioning or sign-language service runs inside this agent. Real accessibility is verified with disabled people using their own technology; legal duties (for example WCAG conformance claims or local accessibility law) need qualified professionals and official sources.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math, variant factor, validation, trilingual page, accessibility example - skip link, visible focus, aria-live, reduced motion, alt text - linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (38xx · Accessibility, Inclusion & Independent Living).
