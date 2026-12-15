# Quick Start

[Home](Home) · [User Guide](User-Guide) · [Testing and Diagnostics](Testing-and-Diagnostics)

## Requirements

- Python 3.10 or later for the local preview launcher.
- A modern browser supporting JavaScript ES modules and structured cloning.
- Node.js 20 or later for the engine tests. npm is needed only if using the package scripts.
- No dependency installation is required to run the current Web preview.

## Windows

From the KeyFlow repository root, double-click `KeyFlow.bat` or run:

```powershell
.\KeyFlow.bat
```

## Linux and macOS

```bash
python3 launcher.py
```

The launcher opens the local application at **http://127.0.0.1:8765/**. It serves only the repository's Web directory and binds to IPv4 loopback. Keep the terminal open during use. Press Ctrl+C to stop it.

If the default port is busy:

```powershell
python launcher.py --port 8766
```

To launch without opening a browser:

```powershell
python launcher.py --no-browser
```

Port 0 is supported for an operating-system-assigned temporary port; the terminal prints the selected URL.

## First session

1. Open the sample measurement form, SCI-001.
2. Select the English form language.
3. Enter a fictional measurement name, a numeric value, a unit and a non-negative standard uncertainty.
4. Add an optional method note.
5. Validate the response.
6. Download a test response if successful, or correct the highlighted fields.

For example, a synthetic measurement can use a temperature of 23.4 °C with a standard uncertainty of 0.2.

The displayed form and downloaded response are **local drafts**, not official submissions or validated scientific evidence.

## Run checks

```bash
npm test
npm run check
```

Alternatively, without npm:

```bash
node --test tests/engine.test.mjs
```

See [Testing and Diagnostics](Testing-and-Diagnostics) for test scope and known qualification gaps.

## Troubleshooting

| Symptom | Action |
| --- | --- |
| Python not found | Install or select Python 3.10+ and check the executable on PATH. |
| Port already in use | Stop the existing local server or use another port. |
| Blank page | Use the HTTP launcher rather than opening index.html as a file. Check browser developer errors. |
| Imported blueprint rejected | Inspect the reported field paths; check the supported subset in [Form Blueprints](Form-Blueprints). |
| Node not found | Install or select Node.js 20+ if you intend to run the checks. |
| Missing label | Add a translation for the stable key; see [Multilingual Architecture](Multilingual-Architecture). |

Do not expose the preview to public or institutional networks, and use fictional test data only.
