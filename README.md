# 🤖 Automated Data Cleaning & Dashboard Pipeline (n8n)

An end-to-end automated data pipeline built with **n8n** that watches a Google Drive folder, cleans uploaded Excel/CSV files, generates a visual dashboard, and uploads the results back to Google Drive — all without writing a single manual line of processing code.

---

## 📋 Table of Contents

- [What This Pipeline Does](#what-this-pipeline-does)
- [Pipeline Architecture](#pipeline-architecture)
- [Prerequisites](#prerequisites)
- [Step 1 — Install Docker](#step-1--install-docker)
- [Step 2 — Run n8n on Docker](#step-2--run-n8n-on-docker)
- [Step 3 — Open n8n in Browser](#step-3--open-n8n-in-browser)
- [Step 4 — Set Up Google OAuth Credentials](#step-4--set-up-google-oauth-credentials)
- [Step 5 — Import the Workflow](#step-5--import-the-workflow)
- [Step 6 — Configure the Workflow](#step-6--configure-the-workflow)
- [Step 7 — Activate and Test](#step-7--activate-and-test)
- [Data Cleaning Rules](#data-cleaning-rules)
- [Folder Structure](#folder-structure)
- [Troubleshooting](#troubleshooting)

---

## What This Pipeline Does

| Step | Action |
|------|--------|
| 🔍 **Watch** | Monitors a Google Drive folder every minute for new Excel/CSV files |
| ⬇️ **Download** | Downloads the uploaded file automatically |
| 🧹 **Clean** | Applies 15+ data cleaning rules (dedup, fix dates, standardize text, impute nulls, fix emails/phones, etc.) |
| 📊 **Dashboard** | Generates an HTML dashboard with charts and KPI cards |
| ☁️ **Upload** | Saves the cleaned `.xlsx` and the dashboard back to Google Drive |

---

## Pipeline Architecture

```
Google Drive Trigger
        │
        ▼
  Download File
        │
        ▼
 Extract from XLS
        │
        ▼
 Data Cleaning (JS)        ← 15+ cleaning rules applied here
        │
        ▼
  Convert to XLSX
        │
        ▼
  Upload Cleaned File
        │
        ▼
 Download Cleaned File
        │
        ▼
Extract from XLSX
        │
        ▼
 EDA & Stats (JS)          ← computes summaries, distributions
        │
        ▼
Dashboard Generator (JS)   ← builds HTML dashboard
        │
        ▼
  Upload Dashboard
```

---

## Prerequisites

Before starting, make sure you have:

- A computer running **Windows 10/11**, **macOS**, or **Linux**
- **Docker Desktop** installed (instructions below)
- A **Google account** with Google Drive access
- A **Google Cloud Console** account (free) to create OAuth credentials
- Internet connection

---

## Step 1 — Install Docker

### Windows / macOS
1. Go to [https://www.docker.com/products/docker-desktop](https://www.docker.com/products/docker-desktop)
2. Download and install **Docker Desktop**
3. After install, open Docker Desktop and wait for the engine to start (whale icon in taskbar turns steady)
4. Open a terminal (PowerShell on Windows, Terminal on Mac) and verify:
```bash
docker --version
# Should print: Docker version 24.x.x or higher
```

### Linux (Ubuntu/Debian)
```bash
sudo apt update
sudo apt install -y docker.io docker-compose
sudo systemctl start docker
sudo systemctl enable docker
sudo usermod -aG docker $USER
# Log out and back in for group change to apply
```

---

## Step 2 — Run n8n on Docker

### Option A — Quick Start (single command)

```bash
docker run -it --rm \
  --name n8n \
  -p 5678:5678 \
  -v n8n_data:/home/node/.n8n \
  docker.n8n.io/n8nio/n8n
```

> ⚠️ This works but data is lost if the container is removed. Use Option B for persistent setup.

---

### Option B — Recommended (docker-compose with persistent storage)

**1. Create a project folder:**
```bash
mkdir n8n-pipeline
cd n8n-pipeline
```

**2. Create a `docker-compose.yml` file:**
```yaml
version: "3.8"

services:
  n8n:
    image: docker.n8n.io/n8nio/n8n
    container_name: n8n
    restart: unless-stopped
    ports:
      - "5678:5678"
    environment:
      - N8N_BASIC_AUTH_ACTIVE=true
      - N8N_BASIC_AUTH_USER=admin
      - N8N_BASIC_AUTH_PASSWORD=changeme123
      - N8N_HOST=localhost
      - N8N_PORT=5678
      - N8N_PROTOCOL=http
      - WEBHOOK_URL=http://localhost:5678
      - GENERIC_TIMEZONE=Asia/Kolkata
      - N8N_ENCRYPTION_KEY=your_random_32char_secret_key_here
    volumes:
      - n8n_data:/home/node/.n8n
      - ./workflows:/workflows

volumes:
  n8n_data:
```

> 💡 Replace `Asia/Kolkata` with your timezone. Replace `N8N_ENCRYPTION_KEY` with any random 32-character string (e.g. generate one at https://randomkeygen.com).

**3. Start n8n:**
```bash
docker-compose up -d
```

**4. Check it's running:**
```bash
docker-compose logs -f
# You should see: "n8n ready on 0.0.0.0, port 5678"
```

**5. To stop n8n:**
```bash
docker-compose down
```

**6. To update n8n to the latest version:**
```bash
docker-compose pull
docker-compose up -d
```

---

## Step 3 — Open n8n in Browser

1. Open your browser and go to: **http://localhost:5678**
2. Log in with:
   - Username: `admin`
   - Password: `changeme123` (or whatever you set above)
3. You'll land on the n8n dashboard — you're ready to set up credentials.

---

## Step 4 — Set Up Google OAuth Credentials

This is the most important step. The workflow needs permission to access your Google Drive.

### 4a — Create a Google Cloud Project

1. Go to [https://console.cloud.google.com](https://console.cloud.google.com)
2. Click the project dropdown at the top → **New Project**
3. Name it `n8n-pipeline` → click **Create**
4. Make sure your new project is selected in the top dropdown

### 4b — Enable Google Drive API

1. In the left menu → **APIs & Services** → **Library**
2. Search for `Google Drive API` → click it → click **Enable**
3. Search for `Google Sheets API` → click it → click **Enable**

### 4c — Create OAuth 2.0 Credentials

1. In the left menu → **APIs & Services** → **Credentials**
2. Click **+ Create Credentials** → **OAuth client ID**
3. If prompted, click **Configure Consent Screen** first:
   - Choose **External** → **Create**
   - Fill in App name: `n8n Pipeline`
   - Fill in your email for support and developer contact
   - Click **Save and Continue** through all steps
   - On the last page, click **Back to Dashboard**
4. Back on Credentials → **+ Create Credentials** → **OAuth client ID**
5. Application type: **Web application**
6. Name: `n8n`
7. Under **Authorized redirect URIs**, click **Add URI** and enter:
   ```
   http://localhost:5678/rest/oauth2-credential/callback
   ```
8. Click **Create**
9. A popup shows your **Client ID** and **Client Secret** — copy both and save them somewhere safe

### 4d — Add Google Drive Credential in n8n

1. In n8n, go to **Settings** (bottom left gear icon) → **Credentials**
2. Click **+ Add Credential**
3. Search for `Google Drive OAuth2 API` → select it
4. Enter your **Client ID** and **Client Secret** from step 4c
5. Click **Connect my account** → a Google popup opens
6. Choose your Google account → click **Allow**
7. You'll be redirected back to n8n — the credential turns green ✅
8. Name it `Google Drive account` → **Save**

> ⚠️ If you get a "This app isn't verified" warning on the Google popup, click **Advanced** → **Go to n8n Pipeline (unsafe)** → **Allow**. This is normal for personal/development OAuth apps.

---

## Step 5 — Import the Workflow

1. In n8n, click **Workflows** in the left sidebar
2. Click **+ Add Workflow** → then click the **...** menu (top right) → **Import from File**
3. Select the file: `Automated_Data_Cleaning_Dashboard_Pipeline_JSON_Code_.json`
4. The workflow opens in the canvas with all nodes loaded

---

## Step 6 — Configure the Workflow

After importing, update two things:

### 6a — Set your Google Drive folder

1. Click the **Google Drive Trigger** node
2. Under **Folder to Watch**, click the folder picker
3. Navigate to the Google Drive folder you want to monitor (e.g. create a folder called `DataUpload`)
4. Select it and **Save**

### 6b — Re-link credentials on all Google Drive nodes

Because credentials are tied to your account (not transferable from someone else's export), you need to re-link them:

1. Click each orange/red node that shows a credential error
2. In the **Credential** dropdown, select `Google Drive account` (the one you created in Step 4d)
3. Do this for: `Download file`, `Upload file`, `Download file1`, `Upload file1`
4. Click **Save** on each

### 6c — Set upload destination folder (optional)

1. Click the **Upload file** node
2. Under **Parent Folder**, select where cleaned files should be saved (e.g. a folder called `CleanedOutput`)
3. Repeat for **Upload file1** (dashboard destination)

---

## Step 7 — Activate and Test

### Activate the workflow
1. Toggle the **Active** switch at the top right of the workflow canvas to **ON**
2. The workflow now runs automatically every minute, watching your Drive folder

### Test it manually
1. Upload any `.xlsx` or `.xls` file to your watched Google Drive folder
2. Wait up to 60 seconds
3. Check the **Executions** tab in n8n — you should see a successful run
4. Open your output folder in Google Drive — you'll find:
   - `yourfilename-cleaned.xlsx` — the cleaned data
   - `dashboard.html` — the visual dashboard

### View the dashboard
1. Download `dashboard.html` from Drive
2. Open it in any browser — it shows charts, KPI cards, and data tables

---

## Data Cleaning Rules

The pipeline automatically applies these rules to any uploaded file:

| Rule | What it does |
|------|-------------|
| **Deduplication** | Removes duplicate rows by first column (ID) |
| **Date fixing** | Normalizes all date formats to `YYYY-MM-DD` |
| **Time fixing** | Fixes Excel ghost times (`1899-12-31T08:00`) |
| **Text cleanup** | Trims whitespace, applies Title Case |
| **Null imputation** | Fills missing numbers with column mean/median |
| **Email validation** | Removes invalid emails, lowercases valid ones |
| **Phone cleaning** | Strips non-digits, validates length (7–15 digits) |
| **Gender standardization** | `m/male/man` → `Male`, `f/female/woman` → `Female` |
| **City spell check** | Fixes common misspellings (London, Manchester, etc.) |
| **Severity mapping** | `minor` → `Slight`, `critical` → `Fatal`, etc. |
| **Boolean standardization** | `yes/true/1/active` → `Yes`, `no/false/0` → `No` |
| **Column name cleanup** | Replaces spaces with `_`, removes special characters |
| **Empty row removal** | Drops completely empty rows |
| **Empty column removal** | Drops completely empty columns |
| **Outlier handling** | Clamps age (0–120), speed (0–400), etc. to valid ranges |
| **Derived columns** | Adds `Derived_Total` and `Derived_Average` for numeric cols |
| **Sorting** | Sorts output by first date column |

---

## Folder Structure

```
n8n-pipeline/
│
├── docker-compose.yml                                    # Docker config
├── README.md                                             # This file
├── Automated_Data_Cleaning_Dashboard_Pipeline_JSON_Code_.json   # n8n workflow
└── sample_data/
    └── sample_dirty_data.xlsx                            # Test file (optional)
```

---

## Troubleshooting

**n8n doesn't open in browser**
```bash
# Check if container is running
docker ps
# Check logs for errors
docker-compose logs n8n
```

**Google Drive Trigger not firing**
- Make sure the workflow is **Active** (toggle ON)
- The trigger polls every minute — wait at least 60 seconds after uploading
- Verify the credential is connected (green tick in the node)

**OAuth redirect error during Google login**
- Make sure your redirect URI in Google Cloud Console exactly matches:
  `http://localhost:5678/rest/oauth2-credential/callback`
- No trailing slash, no https if running locally

**"This app isn't verified" warning from Google**
- This is expected for personal OAuth apps
- Click **Advanced** → **Go to n8n Pipeline (unsafe)** → **Allow**

**Credential shows red/broken after import**
- Credentials are not portable between n8n instances
- Re-create the Google Drive credential in your n8n and re-link it to each node

**Container data lost after restart**
- Make sure you're using the `docker-compose.yml` with the `n8n_data` volume
- Run `docker volume ls` to confirm the volume exists

**Port 5678 already in use**
```bash
# Change the port in docker-compose.yml
ports:
  - "5679:5678"   # use 5679 instead
# Then open http://localhost:5679
```

---

## License

MIT — free to use, modify, and distribute.

---

## Author

Built with [n8n](https://n8n.io) — the fair-code workflow automation platform.
