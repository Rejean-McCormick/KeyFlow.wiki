# Testing and Diagnostics

[Home](Home) · [Quick Start](Quick-Start) · [Implementation Status](Implementation-Status)

KeyFlow's quality strategy distinguishes static structure, executable behavior, browser acceptance and real institutional/consumer qualification.

## Engine tests

From the KeyFlow root with Node.js 20+:

```bash
npm test
npm run check
```

The engine tests exercise reusable block resolution, duplicate identifiers, unsupported declarations, numeric typing, negative uncertainty, unknown response fields, translation fallback, local draft constraints and additional boundary cases. The check script also verifies JavaScript syntax.

Optional browser scenario, if Python Playwright and its Chromium browser are already installed:

```bash
python tests/browser_smoke.py
```

The scenario is intended to exercise composition, locale switching, typed validation, local download and the mobile viewport. It was not qualified in the delivery environment.

## LevelUpDiag-KeyFlow

The diagnostic is a **separate application**. Do not install it inside the target repository.

On Windows, launch RUN_KEYFLOW_DIAG.bat in its own folder. Choose the KeyFlow target and either the baseline or standard campaign.

CLI example, from the diagnostics repository:

```powershell
python levelupdiag.py --target "C:\mycode\UCKK\KeyFlow(formulaires)" run baseline
python levelupdiag.py --target "C:\mycode\UCKK\KeyFlow(formulaires)" run standard
```

The diagnostic default campaign acts on a trusted checkout. It does not install dependencies or perform remote deployment; standard executes local code and an ephemeral loopback service. It is not a sandbox.

| Level | Evidence |
| --- | --- |
| N00 | Diagnostic integrity |
| N01 | Target context |
| N02 | Repository inventory |
| N03 | Repository hygiene |
| N04 | Tooling discovery |
| N06 | Security hygiene heuristics |
| N07 | KeyFlow documentation |
| N08 | Local implementation contract |
| N09 | Engine and input validation tests |
| N10 | Ephemeral loopback HTTP smoke test |

Baseline focuses on inventory and documentation. Standard adds the local runtime, engine and HTTP levels. Reports remain under the diagnostics application's .levelupdiag/runs/ directory; latest.json identifies the most recent run.

The diagnostic distinguishes PASS, WARN, FAIL, BLOCKED, SKIP, PARTIAL, ERROR, INFRA_ERROR and CONFIG_ERROR. Required unavailable evidence cannot be counted as passing.

## Recorded delivery evidence

**15 December 2026, 0.1.0 local candidate:**

| Check | Recorded result |
| --- | --- |
| Engine tests | 16/16 passed |
| JavaScript syntax | Checked successfully |
| Diagnostic self-tests | 5/5 passed |
| Standard campaign | 9 PASS, 1 WARN |
| WARN condition | Extracted delivery directory did not contain a Git repository |
| Historical documentation-only snapshot | Runtime levels BLOCKED, correctly not accepted as PASS |
| Browser scenario | Not executed through acceptance; Chromium binary unavailable |
| Windows, production, Katalyse integration | Not qualified |

These results are historical delivery observations, not a promise of the status of every checkout. Re-run the checks after any change. Generic security hygiene checks are not security certification.
