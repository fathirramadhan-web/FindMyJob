# FindMyJob — Automated Job Search & Application Assistant

**FindMyJob** is a Python and Playwright CLI tool that streamlines the job search pipeline from resume parsing to application submission with a **human-in-the-loop** workflow. It automates CV analysis, multi-portal job scraping, cross-site deduplication, match scoring, two-way synchronization with Google Sheets (without an API key), Windows desktop notifications, and application form autofill.

> [!IMPORTANT]
> **Human-in-the-Loop Principle:** FindMyJob does **not** bypass CAPTCHAs/anti-bot checks and does **not** automatically click the final *Submit* button. Job approval (*ACC*), 2FA/verification challenges, and final review before submitting always remain under the user's control.

---

## Table of Contents

1. [End-to-End Workflow](#end-to-end-workflow)
2. [Architecture & System Components](#architecture--system-components)
3. [Project Structure](#project-structure)
4. [Installation & Initial Setup](#installation--initial-setup)
5. [CLI Command Reference](#cli-command-reference)
6. [Data Schema & Pipeline Stages](#data-schema--pipeline-stages)
7. [Scheduled Automation (Windows Task Scheduler)](#scheduled-automation-windows-task-scheduler)
8. [Technical Notes & Troubleshooting](#technical-notes--troubleshooting)

---

## End-to-End Workflow

FindMyJob operates around two primary loops: **job discovery & review** and **assisted application execution**.

```mermaid
flowchart TD
    A["User CV<br/>(data/cv.pdf / .txt / .md / .docx)"] --> B["Profile & Role Query Extraction<br/>(cv.py)"]
    B --> C["Multi-Site Job Scraping<br/>JobStreet, Indeed, LinkedIn, Glints, Glassdoor<br/>(hunt.py + gm.py)"]
    C --> D["Enrich Description & Salary<br/>Cross-Site Deduplication & CV Scoring<br/>(sheet.py + cv.py)"]
    D --> E[("Local Database<br/>data/jobs-pipeline.xlsx")]
    E -->|"sinkron (clear + paste TSV)"| F["Personal Google Sheet<br/>(gsheet.py)"]
    F -->|"Review & set acc=ya/tidak, tahap, catatan"| G{"Manual ACC<br/>Decision"}
    G -->|"tarik (CSV export & merge)"| E
    E -->|"Windows Toast every 10 min<br/>(cron/cek_acc.bat)"| H["Approved Queue<br/>(acc = ya)"]
    H -->|"apply / apply-semua"| I{"Check Form Type"}
    I -->|"External ATS"| J["Save URL in catatan &<br/>set tahap = manual-eksternal"]
    I -->|"In-Portal Form"| K["Dismiss Popups + Autofill Fields,<br/>Upload CV, Cover Letter & Glints Skill Ratings"]
    K --> L["Manual Review in Browser & Click Submit"]
    L --> M["Confirm in Terminal -><br/>tahap = terkirim + tanggal_apply"]
```

### Workflow Steps

1. **CV Analysis (`profil`)**: Extracts text from the CV to build a weighted skill profile, derive target role queries (`queries`), and extract contact info (`email`, `phone`) and years of experience.
2. **Job Search & Enrichment (`cari` / `jalankan`)**: Pairs CV-derived queries with configured locations (`config.py`) and scrapes target portals via Playwright (`headless=False`) or LinkedIn's Guest API. Newly discovered listings are enriched with full descriptions and salary info (up to `DESC_LIMIT` per batch).
3. **Deduplication & Scoring (`sheet.py`, `cv.py`)**: Normalizes company names and job titles to prevent duplicate entries across portals or URL variants, then computes a `0–100` match score along with `skill_cocok` (matched skills) and `skill_kurang` (missing skills).
4. **Google Sheets Sync (`sinkron` & `tarik`)**: Pushes the local pipeline to Google Sheets for convenient review anywhere. You edit `acc` (`ya`/`tidak`), `tahap`, or `catatan` directly in Google Sheets, and `tarik` merges those edits back into the local `.xlsx` file.
5. **Notifications & Assisted Apply (`cek_acc.bat`, `apply` / `apply-semua`)**: When approved rows (`acc=ya`) are pending, Windows displays a Balloon Tip notification. Running `apply` or `apply-semua` opens the listing in Chrome, fills form fields from `profil.json` (plus multi-step skill/language ratings on Glints), and pauses so you can inspect everything before clicking *Submit*.

---

## Architecture & System Components

FindMyJob follows a modular design with clear separation of responsibilities:

```mermaid
flowchart LR
    CLI["main.py<br/>(CLI & Orchestration)"] --> CV["cv.py<br/>(CV Parser & Scoring)"]
    CLI --> HUNT["hunt.py<br/>(Listing & Detail Scraper)"]
    CLI --> SHEET["sheet.py<br/>(XLSX Storage & Dedup)"]
    CLI --> GSHEET["gsheet.py<br/>(Google Sheets Sync)"]
    CLI --> APPLY["apply.py<br/>(Autofill & Glints Skill Form)"]
    CLI --> GM["gm.py<br/>(Persistent Browser & SSO)"]

    HUNT --> GM
    GSHEET --> GM
    LOGIN["login.py<br/>(Initial Multi-Site Login)"] --> GM
    TEST["apply_test.py<br/>(Autofill Dry-Run + Screenshot)"] --> APPLY
    TEST --> GM

    CFG["config.py<br/>(Paths, Locations, Selectors, Auth)"] -.-> CLI
    CFG -.-> CV
    CFG -.-> HUNT
    CFG -.-> SHEET
    CFG -.-> GSHEET
    CFG -.-> APPLY
    CFG -.-> GM

    CRON["cron/<br/>jalankan.bat & cek_acc.bat"] --> CLI
    CRON --> NOTIF["cron/list_acc.py &<br/>notify_acc.ps1"] --> SHEET
```

### Module Responsibilities

| Module / File | Role & Core Behavior |
| :--- | :--- |
| [`main.py`](../main.py) | Main `FindMyJob` CLI entry point. Implements all subcommands (`profil`, `cari`, `review`, `acc`, `apply`, `apply-semua`, `open`, `perbarui`, `sinkron`, `tarik`, `reskor`, `rapikan`, `jalankan`), handles opening apply modals/forms (`_open_apply_form`), strips promotional overlays (`_close_popups`), and drives Glints multi-step forms (`_glints_advance_fill`). |
| [`config.py`](../config.py) | Central configuration for directories (`data/`, `secrets/`, `session/`), per-site account/profile mapping (`SITE_ACCOUNTS`), default locations (`LOCATIONS`), scraping limits (`MAX_PAGES`, `MAX_QUERIES`, `MAX_SEARCHES`, `DESC_LIMIT`), site URLs and CSS selectors (`SITES`), Google Sheet URL (`GSHEET_SHEET_URL`), and anti-bot patterns (`BOT_PATTERNS`). |
| [`cv.py`](../cv.py) | Extracts CV text from PDF (`pdfplumber`), DOCX (`zipfile` + XML stripping), and TXT/MD. Detects skill blocks and weights skills by frequency (`1–12`), derives up to `MAX_QUERIES` role queries from the CV text, and computes job match scores (`score()`). |
| [`gm.py`](../gm.py) | Manages persistent Chromium sessions (`headless=False`, `--disable-blink-features=AutomationControlled`) under `session/browser_profile`. Handles Google Sign-In (`login_google`) and SSO flows for JobStreet and Glints, pausing for manual intervention if 2FA or CAPTCHA appears. |
| [`login.py`](../login.py) | Utility script to sign in sequentially to **LinkedIn**, **Indeed**, **JobStreet**, and **Glints** so browser sessions are cached prior to automated runs. |
| [`hunt.py`](../hunt.py) | Job scraper supporting two modes: (1) **Guest API scraping** for LinkedIn (`jobs-guest/jobs/api/seeMoreJobPostings/search`), and (2) **Browser scraping** for Indeed, JobStreet, Glints, and Glassdoor (supports infinite scroll, `aria-label` parsing, pagination, and anti-bot detection). Provides `enrich()` and `fetch_details()` for full descriptions and salaries. |
| [`sheet.py`](../sheet.py) | Local `openpyxl` persistence layer (`data/jobs-pipeline.xlsx`, with automatic migration from legacy CSV). Configures header styling, freeze panes, auto-filter, Excel dropdown data validation for `acc` and `tahap`, and cross-site deduplication via normalized `sha1(company\|title)`. |
| [`gsheet.py`](../gsheet.py) | Keyless Google Sheets sync via browser automation. `push()` serializes rows as TSV, writes to the clipboard, and pastes via `Ctrl+V`; `pull()` fetches `export?format=csv` using browser session cookies, and `merge_edits()` updates only editable columns (`acc`, `tahap`, `catatan`). See [`docs/SHEET.md`](./SHEET.md) for technical notes. |
| [`apply.py`](../apply.py) | Form autofill engine powered by `profil.json`. Matches field labels/attributes to `nama`, `first`/`last name`, `email`, `telepon`, `linkedin`, `portfolio`, CV file upload, and cover letter `textarea`s. Also implements `fill_glints_skill_ratings()` to fill Glints technical skill, language, and work-duration radio groups against the user's CV. |
| [`apply_test.py`](../apply_test.py) | Dry-run autofill tester for a single approved job ID. Opens the form, runs autofill + cover letter insertion, saves `apply_test.png`, and exits without submitting or changing stage. |
| [`cron/`](../cron) | Windows Task Scheduler scripts: `jalankan.bat` (periodic full pipeline), `cek_acc.bat` (pull Sheet edits + trigger notification), `list_acc.py` (reads approved queue), and `notify_acc.ps1` (shows Windows Balloon Tip). |

### Key Mechanisms

#### 1. Role Query Derivation & Scoring Algorithm (`cv.py`)
- **Query Derivation (`derive_queries`)**: Extracts up to `MAX_QUERIES` (5) search queries from the CV without hardcoding—matching patterns such as `seeking ... role/position/job`, `Role: ...` lines, or `|`-delimited header lines within the first 8 lines containing role keywords (`engineer`, `developer`, `scientist`, `analyst`, `programmer`, `architect`, `specialist`, `manager`, `designer`, `administrator`).
- **Scoring (`score`)**:
  - Selects the top 15 weighted skills from the CV as core skills.
  - Awards up to `70` points proportional to the matched skill weights found in `title + description + company`.
  - Adds up to `20` bonus points (`+4` per CV skill appearing directly in the job title).
  - Caps the final score at `100`, while recording `skill_cocok` and up to 8 `skill_kurang` terms extracted from comma-separated requirement lines in the job description.

#### 2. Account & Browser Profile Isolation (`config.py` + `gm.py`)
`config.SITE_ACCOUNTS` separates credentials and browser profiles per portal:
- `indeed`, `jobstreet`, `glints`: use `secrets/account2.txt` and `session/browser_profile/account2`.
- `linkedin`, `glassdoor` (and Google Sheets in `gsheet.py`): use `secrets/account.txt` and the default `session/browser_profile`.

#### 3. Cross-Site Deduplication (`sheet.py`)
`dedupe_key(company, title)` strips legal suffixes (`PT`, `CV`, `Pte`, `Ltd`, `Limited`, `Inc`, `LLC`, `Tbk`, `Persero`, `Group`, `Company`), removes punctuation, collapses whitespace, and hashes `company|title` into a 12-character `sha1` key. Duplicate listings across different portals or tracking URLs are automatically skipped.

#### 4. Application Form Handling & External ATS Detection (`main.py` + `apply.py`)
When running `apply` or `apply-semua`:
1. `_open_apply_form()` clicks common apply buttons (`Lamaran Cepat`, `Lamar`, `Apply`, `Quick apply`, etc.) and checks whether an internal modal/form opens or the link redirects to an external domain (including LinkedIn `/safety/go/` redirects).
2. If an external ATS is detected, the job is automatically marked `tahap = manual-eksternal`, the external URL is saved in `catatan`, and the script moves on.
3. For in-portal forms, `_close_popups()` clears promotional modals, and `apply.autofill()` + `apply.cover_letter()` populate contact details, upload the CV, and fill cover letter fields.
4. On **Glints**, `_glints_advance_fill()` iterates up to 15 steps (`Selanjutnya`): technical skills present in the CV are set to `ADVANCED` (others to `INTERMEDIATE`), recognized languages (`Indonesian`/`English`) to `CONVERSATIONAL` or `ADVANCED` (others to `NONE`/`BASIC`), and work experience duration to `LESS_THAN_ONE_YEAR`.

---

## Project Structure

```text
jobbot/
├── main.py                  # Main CLI & pipeline orchestration
├── config.py                # Paths, locations, accounts, site selectors
├── cv.py                    # CV text extraction, skill profile, queries & scoring
├── hunt.py                  # Job scraper (browser + LinkedIn guest API)
├── gm.py                    # Persistent Chromium context & Google/SSO login
├── login.py                 # Initial login helper for 4 major portals
├── sheet.py                 # Local Excel (.xlsx) storage & deduplication
├── gsheet.py                # Google Sheets sync via clipboard & CSV export
├── apply.py                 # Form autofill & Glints skill rating helper
├── apply_test.py            # Autofill dry-run + screenshot without submitting
├── profil.json              # Personal profile for autofill (user-created, local)
├── cron/
│   ├── jalankan.bat         # Scheduled runner for full pipeline
│   ├── cek_acc.bat          # Scheduled runner to pull ACC edits & notify
│   ├── list_acc.py          # Prints approved jobs queue
│   └── notify_acc.ps1       # Windows Balloon Tip notifier (NotifyIcon)
├── data/
│   ├── profil.example.json  # Autofill profile template
│   ├── cv.pdf               # Default CV (gitignored)
│   ├── jobs-pipeline.xlsx   # Local job database (gitignored)
│   └── jobs-pipeline.csv    # Legacy CSV migration placeholder (gitignored)
├── docs/
│   ├── README.md            # Project documentation
│   └── SHEET.md             # Technical notes on Google Sheets browser sync
├── secrets/                 # Account credentials (gitignored)
│   ├── account.txt          # Primary account (Google Sheets, LinkedIn, Glassdoor)
│   └── account2.txt         # Secondary account (Indeed, JobStreet, Glints)
└── session/                 # Persistent Chromium profiles & cookies (gitignored)
    └── browser_profile/
```

---

## Installation & Initial Setup

### 1. Prerequisites & Dependencies

Install Python 3.10+, required packages, and Playwright's Chromium binary:

```bash
cd <path-to-jobbot>
pip install playwright pdfplumber openpyxl
python -m playwright install chromium
```

Verify the environment:

```bash
python -c "import playwright, pdfplumber, openpyxl; print('deps ok')"
```

### 2. Prepare Your CV & Autofill Profile

- Place your resume at `data/cv.pdf` (or use `.pdf` / `.txt` / `.md` / `.docx` and pass `--cv <path>`).
- Copy [`data/profil.example.json`](../data/profil.example.json) to `profil.json` in the **project root** (`apply.py` reads `profil.json` from the root directory) and fill in your details:

```json
{
  "nama": "Your Full Name",
  "email": "you@example.com",
  "telepon": "08xx-xxxx-xxxx",
  "linkedin": "linkedin.com/in/your-username",
  "portfolio": "github.com/your-username",
  "cv_file": "data/cv.pdf",
  "cover_letter": "Write a short cover letter here."
}
```

> [!NOTE]
> If your CV is stored inside `data/`, set `"cv_file": "data/cv.pdf"` in `profil.json`, since `apply.py` resolves `cv_file` relative to the project root.

### 3. Configure Credentials (`secrets/`)

Create credential files inside `secrets/` (excluded via `.gitignore`):
- `secrets/account.txt` (used for Google Sheets, LinkedIn, Glassdoor)
- `secrets/account2.txt` (used for Indeed, JobStreet, Glints)

File format:

```ini
email=you@gmail.com
password=your_password
```

### 4. Set Google Sheet URL

Set the `FINDMYJOB_SHEET_URL` environment variable to your private Google Sheet edit URL (or update the fallback in `config.py`):

```powershell
$env:FINDMYJOB_SHEET_URL = "https://docs.google.com/spreadsheets/d/<YOUR_SHEET_ID>/edit#gid=0"
```

Persist it in Windows Environment Variables if using scheduled tasks.

### 5. Initial Login (Cache Browser Sessions)

Sign in once so cookies and sessions are stored under `session/browser_profile/`:

```bash
# Sign in to LinkedIn, Indeed, JobStreet, and Glints sequentially
python login.py

# Or open a single site manually
python main.py open --site glints
```

If Google or a job portal prompts for 2FA or a CAPTCHA, complete it manually in the open browser window.

---

## CLI Command Reference

| Command | Description |
| :--- | :--- |
| `python main.py profil [--cv PATH]` | Prints target roles, top 10 weighted skills, contact details, and experience extracted from the CV. |
| `python main.py cari [--site SITE] [--q QUERY] [--loc LOCATIONS] [--cv PATH] [--desc]` | Searches `indeed`, `linkedin`, `jobstreet`, `glints`, or `glassdoor`. Defaults to CV-derived queries and `config.LOCATIONS` (up to `MAX_SEARCHES = 6` query×location pairs). Enriches new jobs up to `DESC_LIMIT = 8`. |
| `python main.py review` | Lists all jobs in `data/jobs-pipeline.xlsx` sorted from highest to lowest score. |
| `python main.py acc <id-prefix> ya\|tidak [--note NOTE]` | Approves or rejects a job locally (first attempts to pull latest edits from Google Sheets). |
| `python main.py perbarui [--site SITE] [--desc] [--limit N]` | Backfills missing `gaji` (and `deskripsi` when `--desc` is passed) on existing rows. |
| `python main.py reskor [--cv PATH]` | Recomputes `skor`, `skill_cocok`, and `skill_kurang` across all rows against the CV. |
| `python main.py rapikan` | Merges duplicate rows across sites/URLs using `dedupe_key(company, title)`. |
| `python main.py sinkron` | Pushes all rows from `data/jobs-pipeline.xlsx` to Google Sheets (clear grid + TSV paste). |
| `python main.py tarik` | Pulls edits to `acc`, `tahap`, and `catatan` from Google Sheets into `data/jobs-pipeline.xlsx`. |
| `python main.py open --site <site>` | Opens a persistent browser session for manual login or inspection. |
| `python main.py apply <id-prefix>` | Opens a single approved job, runs autofill + cover letter, and pauses for manual review before submission. |
| `python main.py apply-semua` | Loops through all approved jobs (`acc=ya`), running autofill (plus Glints skill-rating steps) with a manual review pause per listing. |
| `python main.py jalankan [--limit N]` | Runs the full pipeline: `tarik` -> `cari` (`jobstreet`, `indeed`, `linkedin`, `glints`) -> `reskor` -> `perbarui` (default limit `10`) -> `sinkron` -> prints approved queue summary. |

**Additional helper scripts:**

```bash
python login.py                    # Interactive login across LinkedIn, Indeed, JobStreet, Glints
python apply_test.py <id-prefix>   # Dry-run autofill on 1 job -> saves apply_test.png (does not submit)
```

---

## Data Schema & Pipeline Stages

The local database lives in `data/jobs-pipeline.xlsx` (sheet `pipeline`) with 16 columns (`A`–`P`):

| Column | Name | Description |
| :---: | :--- | :--- |
| `A` | `id` | 12-character `sha1` hash of `link\|company\|title` |
| `B` | `perusahaan` | Company name |
| `C` | `posisi` | Job title |
| `D` | `sumber` | Source portal (`indeed`, `linkedin`, `jobstreet`, `glints`, `glassdoor`) |
| `E` | `lokasi` | Job location |
| `F` | `gaji` | Salary range/info (when available) |
| `G` | `ditemukan` | Discovery timestamp (`YYYY-MM-DD HH:MM`) |
| `H` | `deskripsi` | Job description (truncated to 4,000 characters) |
| `I` | `link` | Direct listing URL |
| `J` | `skor` | CV match score (`0–100`) |
| `K` | `skill_cocok` | Matched CV skills |
| `L` | `skill_kurang` | Keywords from the listing not found in the CV |
| `M` | `acc` | Approval status: `ya`, `tidak`, or `belum` (Excel dropdown validation) |
| `N` | `tahap` | Current application stage (Excel dropdown validation) |
| `O` | `tanggal_apply` | Timestamp automatically recorded when set to `terkirim` |
| `P` | `catatan` | Manual notes or external ATS URL |

### Stage Lifecycle (`tahap`)

```text
perlu-review ──▶ disetujui ──▶ siap-apply ──▶ terkirim ──▶ interview ──▶ ditolak-perusahaan / ditutup
      │              │
      ▼              └──▶ manual-eksternal (set automatically when redirected to an external ATS)
   ditolak
```

> `apply-semua` processes rows where `acc == "ya"` and `tahap` is **not** one of `terkirim`, `ditolak`, `ditutup`, `ditolak-perusahaan`, or `manual-eksternal`.

---

## Scheduled Automation (Windows Task Scheduler)

The `cron/` directory provides batch and PowerShell scripts for background scheduling via Windows Task Scheduler:

- **FindMyJob Scraping (`cron/jalankan.bat`)** — recommended every 2 hours: executes `python main.py jalankan` and appends logs to `cron/jalankan.log`.
- **FindMyJob CekACC (`cron/cek_acc.bat`)** — recommended every 10 minutes: executes `python main.py tarik`, then invokes `cron/notify_acc.ps1` + `cron/list_acc.py` to display a Windows Balloon Tip notification whenever approved (`acc=ya`) jobs are waiting.

> [!WARNING]
> **Machine-Specific Paths:** [`cron/jalankan.bat`](../cron/jalankan.bat), [`cron/cek_acc.bat`](../cron/cek_acc.bat), and [`cron/notify_acc.ps1`](../cron/notify_acc.ps1) currently hardcode the working directory (`F:\jobbot`) and a specific virtual environment `python.exe` path. Update these paths if deploying on another machine or directory.

Inspect or remove scheduled tasks on Windows:

```cmd
schtasks /query | findstr FindMyJob

schtasks /delete /tn "FindMyJob Scraping" /f
schtasks /delete /tn "FindMyJob CekACC" /f
```

---

## Technical Notes & Troubleshooting

- **Anti-Bot & CAPTCHAs**: If a portal shows a verification challenge or blocks scraping, `hunt.py` and `gm.py` pause and prompt for manual resolution in interactive mode. Under *cron* execution (closed `stdin`), the pause is skipped gracefully so scheduled runs do not hang.
- **Site Selector Changes**: Job portals frequently update their DOM. If `cari` returns `0` job cards or fails to extract descriptions/salaries, inspect the page layout and update the CSS selectors under `SITES` in [`config.py`](../config.py).
- **Google Sheets Sync**: `gsheet.py` relies on browser clipboard and CSV export without an API key. Ensure the account in `secrets/account.txt` is signed into Google inside `session/browser_profile/` and avoid interacting with the browser window during the *clear & paste* step. See [`docs/SHEET.md`](./SHEET.md) for implementation details.
- **Security & Privacy**: Never commit `secrets/`, `session/`, CV files, `profil.json`, or `jobs-pipeline.xlsx` to a public repository.
