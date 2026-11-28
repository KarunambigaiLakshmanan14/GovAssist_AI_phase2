# GovAssist AI — Civic Welfare SaaS Platform

GovAssist AI is a Flask-based government scheme discovery, eligibility evaluation, application tracking, officer verification, and B2G SaaS billing platform backed by SQLite.

## Project Structure

```text
GovAssist_AI/
├── app/
│   ├── backend/
│   │   ├── app.py          # Flask entry point & billing schema bootstrap
│   │   ├── db.py           # SQLite initialization & seeded scheme rules
│   │   ├── routes.py       # All Flask routes, auth, eligibility & DB queries
│   │   └── templates.py    # Unified SaaS UI/UX templates & responsive styles
│   ├── database/
│   │   └── govassist.db    # SQLite database (schemes, users, applications, billing)
│   ├── static/             # Static assets directory
│   └── templates/          # Templates directory
├── .env.example            # Sample environment file (no secrets included)
├── requirements.txt        # Python dependencies
└── README.md               # Setup and run instructions
```

## Prerequisites

- **Python 3.10+** installed and added to `PATH`
- **VS Code** (recommended)

---

## Step-by-Step Setup & Run Instructions

### 1. Extract the ZIP File
1. Locate `GovAssist_AI_Updated.zip`.
2. Right-click the ZIP file and choose **Extract All...** (Windows) or double-click / unzip it (macOS/Linux).
3. Extract it to a folder such as `C:\Projects\GovAssist_AI`.

### 2. Open the Project in VS Code
1. Launch **Visual Studio Code**.
2. Click **File → Open Folder...** and select the extracted `GovAssist_AI` folder (the folder containing `requirements.txt` and `app/`).
3. Open the integrated terminal in VS Code via **Terminal → New Terminal** (`Ctrl + ~`).

### 3. Create and Activate a Python Virtual Environment

**Windows (PowerShell):**
```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```
*(If PowerShell blocks script activation, run `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` once, or use Command Prompt: `venv\Scripts\activate.bat`.)*

**macOS / Linux:**
```bash
python3 -m venv venv
source venv/bin/activate
```

### 4. Install Dependencies
With the virtual environment activated (`(venv)` shown in your terminal prompt):
```bash
pip install -r requirements.txt
```

### 5. Optional Environment Configuration
Secrets and private keys are intentionally excluded from this archive. If you configure optional AI keys later, copy `.env.example` to `app/.env` and insert your own key.

### 6. Run the Flask Application
Start the Flask server from the `GovAssist_AI` root folder:
```bash
python app/backend/app.py
```
You should see output indicating the server is running on `http://127.0.0.1:5000`.

### 7. Open in Your Browser
Open your web browser and navigate to:
- **http://127.0.0.1:5000**

---

## Key Portals Included
- **Login & Signup**: `/login`, `/signup`
- **Portal Command Hub**: `/`
- **Citizen Eligibility Portal**: `/citizen` (Common Eligibility, State/Central Level Portals, and 8 Sector Gateways)
- **Eligibility Results & TXT Report Export**: `/check-eligibility`, `/download-report`
- **Application Status Tracker**: `/status-tracker`
- **Super Admin Console**: `/admin`
- **Officer Verification Desk**: `/officer`
- **B2G SaaS Billing & UPI Settlement**: `/admin/billing`
