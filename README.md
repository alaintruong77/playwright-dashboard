# Playwright Automation Dashboard

A lightweight, zero-dependency web dashboard for running **Playwright** test automation without the command line.

Designed for QA teams who need a simple, professional interface to execute and monitor automated tests — no CLI knowledge required.

---

## Features

- **Auto-scan** test suites and specs from the project directory — no hardcoding
- **Run individual specs** or entire suites with a single click
- **Headed / Headless** mode toggle
- **Workers** configuration (suite runs)
- **Real-time status** — active runs tracked server-side, updated every 3 seconds
- **Concurrency limits** — prevents resource overload on shared machines
- **PowerShell windows** — each run opens an independent PS window with live output
- **HTML Report viewer** — open Playwright report directly from the dashboard
- **Light / Dark mode** — preference saved in browser
- **ConstrainedLanguage compatible** — works on corporate policy-managed Windows machines

---

## Requirements

| Requirement | Notes |
|---|---|
| **Node.js** v18+ | https://nodejs.org |
| **Windows** 10 / 11 | PowerShell v5.1+ (pre-installed) |
| **Playwright** project | With `suites/**/e2e/*.spec.ts` structure |

---

## Installation

Copy the following into your Playwright project root:

```
your-project/
├── dashboard/
│   ├── server.js
│   └── public/
│       └── index.html
├── install.bat
└── automation.bat
```

Then run:

```bat
install.bat
```

This will:
1. Verify Node.js is installed
2. Run `npm install` for the project
3. Install Playwright Chromium browser
4. Create the `dashboard/` folder structure
5. Install dashboard dependencies (`express`, `glob`)

---

## Usage

```bat
automation.bat
```

- Starts the server at `http://localhost:3000`
- Opens the browser automatically
- Keep the terminal window open (server log)

---

## Project Structure

```
your-project/
│
├── suites/                        ← Playwright test suites
│   └── <SUITE_NAME>/
│       └── e2e/
│           └── *.spec.ts
│
├── playwright.config.ts
├── package.json
│
├── dashboard/
│   ├── server.js                  ← Express server
│   └── public/
│       └── index.html             ← Dashboard UI
│
├── install.bat
└── automation.bat
```

---

## Concurrency Limits

| Limit | Default |
|---|---|
| Max concurrent spec runs | 4 |
| Max concurrent suite runs | 2 |
| Max total workers | 6 |

Limits are enforced on both client and server. The **Launch** button disables automatically when limits are reached and re-enables when a slot is free.

To change the limits, edit `dashboard/server.js`:

```js
const LIMITS = {
  maxSpecs:        4,
  maxSuites:       2,
  maxTotalWorkers: 6,
};
```

---

## How Runs Work

Each click on **Launch PowerShell & Run** opens a new independent PowerShell window.

**Single spec:**
```powershell
npx playwright test "suites/<SUITE>/e2e/<spec>.spec.ts" --config="playwright.config.ts"
npx playwright test "suites/<SUITE>/e2e/<spec>.spec.ts" --config="playwright.config.ts" --headed
```

**Full suite:**
```powershell
npx playwright test "suites/<SUITE>/e2e" --config="playwright.config.ts" --workers=2
```

The window:
- Streams live Playwright output
- Shows PASSED / FAILED summary at the end
- Stays open until you press ENTER

---

## Corporate / Managed Machines

The dashboard is compatible with **PowerShell ConstrainedLanguage Mode** (common in corporate environments).

- No `.ps1` files are created or executed
- Commands are passed via `-EncodedCommand` (Base64 UTF-16LE)
- All cmdlets used are core cmdlets (`Set-Location`, `Write-Host`, `Get-Content`, `Read-Host`)

---

## Environment Variables

Tests read credentials from a `.env` file in the project root. Create one based on your project needs:

```env
BASE_URL=https://your-app.example.com
USERNAME=your-user
PASSWORD=your-password
```

The `.env` file is excluded from version control via `.gitignore`.

---

## Troubleshooting

| Problem | Solution |
|---|---|
| `Cannot find module 'express'` | Run `install.bat` again |
| `localhost refused to connect` | Make sure `automation.bat` is running |
| PowerShell window does not open | Run `automation.bat` as Administrator |
| Tests fail immediately | Check `.env` credentials and `BASE_URL` |
| Chromium not found | Run `npx playwright install chromium` manually |
| Report not available | Run at least one test first |

---

## Tech Stack

| Layer | Technology |
|---|---|
| Server | Node.js + Express |
| File scanner | glob |
| UI | Vanilla HTML / CSS / JS (no framework) |
| Test runner | Playwright CLI via `child_process.spawn` |
| PS integration | Base64 `-EncodedCommand` |
| Run tracking | In-memory store + 3s polling |

---

## License

MIT
