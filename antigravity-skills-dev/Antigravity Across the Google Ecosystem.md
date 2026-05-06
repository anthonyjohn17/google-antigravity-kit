# Antigravity Across the Google Ecosystem

> **A comprehensive map of how Antigravity integrates with every layer of the Google stack — and how to use that integration to operate at maximum velocity.**

---

## 0. The Mental Model: Antigravity as the Orchestration Layer

Before diving into individual products, internalize the core architecture:

```
┌─────────────────────────────────────────────────────────────────┐
│                    YOUR INTENT (natural language)               │
└────────────────────────────┬────────────────────────────────────┘
                             │
                    ┌────────▼────────┐
                    │  ANTIGRAVITY    │   ← The Brain / Orchestrator
                    │  (this agent)   │
                    └────────┬────────┘
         ┌──────────┬────────┴────────┬──────────┬───────────┐
         ▼          ▼                 ▼          ▼           ▼
    File System   Browser        Terminal     Code       Web Search
    (local repo)  (GCP Console,  (gcloud,     Editor     (docs,
                  AI Studio,     gsutil,      (read/      research)
                  Colab, Drive)  pip, etc.)   write)
```

**The key insight:** Antigravity doesn't *replace* any Google tool. It *drives* them. You stay in one conversation thread while Antigravity navigates the browser, writes code, runs terminal commands, and reads/writes files — all in service of a single goal you expressed in plain English.

---

## 1. Google Drive

### What Antigravity Can Do
| Action | How |
|---|---|
| Read files you've downloaded locally | `view_file` on any local path synced by Drive for Desktop |
| Write markdown/text files to Drive-synced folders | `write_to_file` targeting your `~/Google Drive/...` path |
| Reference Drive content in prompts | Copy a sharing link → Antigravity can `read_url_content` on public Google Docs/Sheets export URLs |
| Organize project assets | Antigravity can create folder structures and move/copy files in your local Drive mount |

### How to Use It Effectively
- **Set up Google Drive for Desktop** so your Drive is a local folder (`~/Library/CloudStorage/GoogleDrive-you@gmail.com/`). Antigravity can then read and write files there directly, and they sync to the cloud automatically.
- **Export patterns for public docs:**
  - Google Doc → `https://docs.google.com/document/d/{ID}/export?format=md`
  - Google Sheet → `https://docs.google.com/spreadsheets/d/{ID}/export?format=csv`
  - Antigravity can fetch these and process the content directly.
- **Store your `.agent/workflows/` in Drive** to keep agent instructions versioned and accessible across machines.

### Limitations
- Antigravity **cannot natively authenticate** to the Google Drive API without you setting up credentials. The workaround is Drive for Desktop (local sync) or public export URLs.
- Antigravity cannot open the Drive web UI and perform drag-and-drop operations reliably — use the terminal or local filesystem instead.

---

## 2. Google Docs

### What Antigravity Can Do
| Action | How |
|---|---|
| Read a Doc's content | Navigate browser to the Doc, read the DOM; or use a public export URL |
| Write/edit a Doc | Navigate browser to the Doc and type — works but is slow |
| Generate Doc-ready content | Write markdown locally, then convert to `.docx` with `pandoc` and upload |
| Create a Doc from scratch | Use the Google Docs API via a Python script Antigravity writes for you |

### The Practical Workflow for Doc Editing
For *light editing* (fixing a paragraph, adding a section):
1. Open the Doc URL in a browser session → Antigravity navigates to it and types.
2. Best for: quick fixes, adding boilerplate sections.

For *heavy editing* (rewriting entire documents, generating reports):
1. Tell Antigravity: *"Generate this report as a markdown file."*
2. Antigravity writes `report.md` locally.
3. You paste into Docs, or Antigravity runs `pandoc report.md -o report.docx` and you upload it.
4. **This is 10x faster** than navigating the Docs UI for large content.

### Power Move: Docs as a Context Source
Paste or share a Google Doc link containing your project spec. Antigravity reads it, extracts requirements, and begins building — turning a Doc into a living engineering brief.

---

## 3. Google Sheets

### What Antigravity Can Do
| Action | How |
|---|---|
| Read sheet data | Fetch CSV export URL, parse locally |
| Write/update a sheet | Use `gspread` Python library — Antigravity writes the script and runs it |
| Analyze data from a Sheet | Download CSV → analyze with pandas in a Python script or Colab notebook |
| Generate a Sheet from data | Antigravity writes data to CSV → you import, or it uses the Sheets API |

### The Practical Workflow
```python
# Antigravity can write and run this for you:
import gspread
from google.oauth2.service_account import Credentials

scope = ["https://spreadsheets.google.com/feeds", "https://www.googleapis.com/auth/drive"]
creds = Credentials.from_service_account_file("service_account.json", scopes=scope)
client = gspread.authorize(creds)
sheet = client.open("My Sheet").sheet1
data = sheet.get_all_records()
```
Once you've set up a service account (one-time), Antigravity can read/write any Sheet you grant it access to.

---

## 4. Google Colab

### The Relationship
Colab is the **interactive research layer** that complements Antigravity's structural development capability. See `Jupyter & Colab.md` for the full spec on this integration.

### What Antigravity Can Do
| Action | How |
|---|---|
| Open a notebook from GitHub | Navigate browser to `colab.research.google.com/github/{user}/{repo}/blob/main/notebook.ipynb` |
| Generate a Colab notebook | Write a `.ipynb` JSON file locally; push to GitHub for Colab to open |
| Scaffold experiment code | Write Python cells as plain `.py` first, then Antigravity converts to `.ipynb` format |
| Read Colab output | If you paste output back into the conversation, Antigravity analyzes it |

### The Canonical Workflow
```
1. IDEATE in conversation with Antigravity
   ↓
2. PROTOTYPE: Antigravity writes a .ipynb notebook file with structured cells
   ↓
3. EXECUTE in Colab (GPU/TPU in the cloud)
   ↓
4. PASTE output/results back → Antigravity analyzes, iterates
   ↓
5. IMPLEMENT: Antigravity moves proven logic into a proper Python module in your repo
```

### Power Moves
- **"Write me a Colab notebook that fine-tunes Gemma on this dataset"** → Antigravity generates the full `.ipynb`, you open it in Colab with one click.
- **Colab + Drive:** Mount Drive in Colab (`drive.mount('/content/drive')`) and point it at your Drive-synced project folder. Antigravity-written files appear instantly in Colab.

---

## 5. Google AI Studio

### What It Is
AI Studio (`aistudio.google.com`) is Google's **prompt engineering and API experimentation** environment for Gemini models. It gives you:
- Direct access to Gemini 1.5 Pro, Flash, Ultra (with your AI Pro plan)
- Context window experiments (up to 1M tokens)
- System instruction configuration
- API key generation for projects

### What Antigravity Can Do
| Action | How |
|---|---|
| Navigate to AI Studio | Opens browser, navigates the UI |
| Retrieve your API key | Navigates to the API keys page |
| Read prompt outputs | Browser DOM reading |
| Generate API integration code | Writes Python/JS code using the `google-generativeai` SDK |

### The Practical Division of Labor
| Use AI Studio for... | Use Antigravity for... |
|---|---|
| Interactive prompt tuning | Automating API calls in code |
| Exploring model parameters (temp, top-p) | Building production pipelines |
| Testing system instructions | Writing agents that call Gemini |
| One-off large-context analysis | Repeatable, scripted analysis |

### Power Move: Antigravity → AI Studio API
```python
# Antigravity writes this, runs it with your key from AI Studio:
import google.generativeai as genai

genai.configure(api_key="YOUR_AI_STUDIO_KEY")
model = genai.GenerativeModel("gemini-1.5-pro")

response = model.generate_content("Analyze this codebase and suggest improvements...")
print(response.text)
```
Your AI Pro plan's API quota flows through this key.

---

## 6. Vertex AI (GCP)

### What It Is
Vertex AI is Google Cloud's **enterprise ML platform** — the production-grade version of AI Studio. With your Google One AI Pro plan, you get credits toward GCP usage.

### What Antigravity Can Do
| Action | How |
|---|---|
| Write Vertex AI SDK code | Generates Python scripts using `google-cloud-aiplatform` |
| Run `gcloud` CLI commands | Via terminal — deploys models, creates endpoints |
| Scaffold ML pipelines (Vertex Pipelines) | Writes pipeline component YAML + Python definitions |
| Configure Workbench notebooks | Navigates GCP Console in browser |
| Deploy a model endpoint | Runs `gcloud ai endpoints deploy-model` |

### The gcloud Interface
Antigravity interacts with GCP most powerfully through the terminal:
```bash
# Antigravity can run these for you after gcloud auth:
gcloud auth login
gcloud config set project YOUR_PROJECT_ID
gcloud ai models list --region=us-central1
gcloud ai endpoints create --display-name="my-endpoint" --region=us-central1
```

### Key Vertex AI Capabilities Accessible via Antigravity
- **Model Garden**: Browse and deploy open models (Gemma, Llama, Mistral)
- **Vertex AI Workbench**: Managed Jupyter notebooks with GCP integration
- **Vertex Pipelines**: Orchestrated ML workflows (KFP-based)
- **Vector Search**: Managed vector database for RAG systems
- **Batch Prediction**: Large-scale inference jobs

---

## 7. Google Cloud Platform (GCP) — Broadly

### Services Antigravity Can Drive via Terminal + Browser

| GCP Service | Antigravity Access Method | Use Case |
|---|---|---|
| **Cloud Storage (GCS)** | `gsutil` commands in terminal | Store datasets, model artifacts, outputs |
| **Cloud Run** | `gcloud run deploy` | Deploy containerized apps Antigravity builds |
| **Cloud Functions** | `gcloud functions deploy` | Deploy serverless functions |
| **BigQuery** | `bq` CLI + Python `google-cloud-bigquery` SDK | Query massive datasets |
| **Cloud SQL / Firestore** | SDK code Antigravity writes | Database operations |
| **Artifact Registry** | `docker push` + `gcloud` | Push container images |
| **Secret Manager** | `gcloud secrets` CLI | Manage API keys and credentials securely |
| **Cloud Scheduler** | Console navigation + `gcloud` | Schedule recurring jobs |
| **Pub/Sub** | SDK code | Event-driven architectures |

### The Deployment Superpower
Antigravity can take you from **"I want a web app"** to **deployed on Cloud Run** in one session:
1. Writes the application code
2. Creates a `Dockerfile`
3. Builds the container: `docker build -t gcr.io/project/app .`
4. Pushes to Artifact Registry: `docker push ...`
5. Deploys: `gcloud run deploy ...`
6. Returns the live URL

---

## 8. Gemini (Consumer + API)

### The Spectrum
```
Gemini.google.com (chat)  →  AI Studio (dev)  →  Vertex AI (enterprise)
     Personal use              API access            Production scale
```

### How Antigravity Relates to Gemini
Antigravity **is powered by** Gemini models. More importantly:
- Antigravity can **write code that calls Gemini** to build your own AI-powered applications
- Antigravity can **orchestrate multi-step Gemini workflows** (chaining prompts, processing outputs)
- Antigravity can **embed Gemini into any pipeline** it builds for you

### Building Gemini-Powered Apps
Tell Antigravity: *"Build me a document summarization tool using Gemini 1.5 Pro."*
Antigravity will:
1. Write a Python/JS app that calls the Gemini API
2. Handle prompt engineering, streaming, error handling
3. Create a UI if needed
4. Deploy it to Cloud Run or serve it locally

---

## 9. Google Search (via Antigravity's Web Search Tool)

Antigravity has a native `search_web` tool that queries the web. This means:
- **Real-time documentation lookup**: "How do I configure VPC peering in GCP?" → Antigravity searches and returns the current answer
- **API reference lookup**: Finds the correct parameter names, SDK versions, endpoints
- **Error resolution**: Pastes your error → Antigravity searches Stack Overflow + GCP docs and applies the fix
- **Research synthesis**: Searches multiple sources and synthesizes findings into a structured document

---

## 10. Google Calendar & Gmail

### Current Capability (via Browser Navigation)
Antigravity can navigate to these services in a browser session, but **automation is limited** compared to dedicated tools. The practical use cases:

| Action | Feasibility |
|---|---|
| Read an email/calendar event you paste | ✅ High — paste content into conversation |
| Draft an email as a markdown file | ✅ High — Antigravity writes it, you send |
| Navigate Gmail and read a specific email | ⚠️ Medium — works but slow/fragile |
| Automated sending via Gmail API | ✅ High — Antigravity writes the Python script |

### Gmail API Workflow
```python
# Antigravity writes this — you just need credentials.json once:
from googleapiclient.discovery import build
from google_auth_oauthlib.flow import InstalledAppFlow

service = build('gmail', 'v1', credentials=creds)
message = service.users().messages().send(userId='me', body=email_message).execute()
```

---

## 11. The Master Workflow: How All These Connect

```
┌─────────────────────────────────────────────────────────────────────┐
│                     A COMPLETE PROJECT LIFECYCLE                    │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  1. BRIEF     → Google Doc (spec) ──→ Antigravity reads it         │
│                                                                     │
│  2. RESEARCH  → Antigravity searches web, reads GCP docs           │
│                                                                     │
│  3. PROTOTYPE → Antigravity writes .ipynb → You run in Colab       │
│                                                                     │
│  4. BUILD     → Antigravity codes in local repo (Drive-synced)     │
│                                                                     │
│  5. DATA      → GCS bucket ←→ BigQuery ←→ Antigravity via gsutil   │
│                                                                     │
│  6. AI LAYER  → Antigravity writes Gemini API calls via AI Studio  │
│                                                                     │
│  7. DEPLOY    → Cloud Run / Cloud Functions via gcloud CLI          │
│                                                                     │
│  8. MONITOR   → Antigravity reads logs: `gcloud logging read`      │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 12. One-Time Setup Checklist (Do This Once, Unlock Everything)

| Setup Step | What It Unlocks |
|---|---|
| ☐ `gcloud auth login` in terminal | All GCP CLI operations |
| ☐ `gcloud auth application-default login` | SDK-based GCP access from Python code |
| ☐ Install Google Drive for Desktop | Read/write to Drive as a local folder |
| ☐ Generate an AI Studio API key | Gemini API access in code |
| ☐ Create a GCP Service Account + download JSON | Sheets, Drive, Gmail API access |
| ☐ `pip install google-cloud-aiplatform google-generativeai gspread google-auth` | Python SDK stack |
| ☐ Set `GOOGLE_APPLICATION_CREDENTIALS` env var | Automatic auth for all GCP SDKs |

---

## 13. What Antigravity Cannot Do (Be Honest About Limits)

| Limitation | Workaround |
|---|---|
| Cannot authenticate OAuth flows interactively | Run auth scripts yourself once; Antigravity uses the stored token |
| Cannot see inside private Docs/Sheets without credentials | Set up service account or Drive for Desktop |
| Browser automation is slower than API calls | Prefer terminal/SDK paths when available |
| Cannot directly use your Google One subscription features (e.g., VPN) | These are consumer features, not developer APIs |
| Cannot receive real-time webhooks or events | Use Cloud Pub/Sub + Cloud Functions for event-driven patterns |

---

## 14. The Efficiency Principles

1. **Prefer the terminal over the browser.** `gcloud`, `gsutil`, `bq`, `gspread` — everything has a CLI or SDK. Antigravity operates orders of magnitude faster through code and terminal than by navigating UIs.

2. **Drive for Desktop is the bridge.** Once installed, your Drive becomes part of the local filesystem. Antigravity can freely read and write there — no API setup needed for basic file operations.

3. **AI Studio API key is your AI Pro unlock.** Generate one key, store it in your environment, and Antigravity can call Gemini programmatically in any script it writes.

4. **The repo is the source of truth.** Every artifact — notebooks, scripts, configs, docs — lives in the repo. Drive syncs it. GitHub backs it up. Colab can open it. This is the architecture that makes everything composable.

5. **Paste outputs back.** When Antigravity can't directly read a result (e.g., Colab output, a GCP Console table), paste it into the conversation. Antigravity analyzes it, extracts what's needed, and continues.

---

*Last updated: March 2026*
*Part of the Antigravity skills framework — see `Jupyter & Colab.md` for the interactive environment spec.*
