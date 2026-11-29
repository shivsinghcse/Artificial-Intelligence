# Day 1 - Installation and Setup

> Goal of Day 1: Install all tools, create all accounts, and make your project folder ready. No coding today.

---

## 1. What Each Tool Will Do

| Tool | Who / What Will Do |
| :--- | :--- |
| **Python** | The programming language. All your AI code will run on this. |
| **VS Code** | Your code editor. You will write all code here. |
| **Python Extension (VS Code)** | Gives VS Code Python support - run code, autocomplete, errors. |
| **Pylance Extension (VS Code)** | Fast type-checking + IntelliSense for Python. Makes coding faster. |
| **Jupyter Extension (VS Code)** | Lets you run `.ipynb` notebooks inside VS Code for experiments. |
| **Git** | Version control. Tracks your code changes and lets you push to GitHub. |
| **GitHub** | Cloud home for your code. Your portfolio + backup. |
| **UV** | Modern Python package manager. Installs libraries 10x faster than pip. Will create your virtual env. |
| **Microsoft Terminal / Windows Terminal** | Your main terminal. You will run all commands here, not in CMD. |
| **Groq Cloud** | **Main LLM.** Fast, free LLM API. Your AI app will talk to this first. |
| **Gemini (Google AI Studio)** | **Backup LLM.** Used when Groq is down / rate-limited. In `.env` it is saved as `GOOGLE_API_KEY`. |
| **Qdrant Cloud** | **Vector Database.** Stores embeddings / memory for your AI app. Your app will search here. |
| **OpenRouter** | **Backup / Multi-model Router.** Gives access to many LLMs from one key. For later days. |

---

## 2. Install Python

1. Go to https://www.python.org/downloads/
2. Download and Install.
3. **IMPORTANT:** On the first install screen, tick ✅ **Add python.exe to PATH**
4. Click Install Now.

**Verify:**
```bash
python --version
```

---

## 3. Install VS Code

1. Go to https://code.visualstudio.com/
2. Download and Install.
3. **IMPORTANT:** During install, tick ✅ **Add to PATH**

### Install Extensions in VS Code

Open VS Code > Extensions (Ctrl + Shift + X) > Install these 3:

1. `Python` by Microsoft
2. `Pylance` by Microsoft
3. `Jupyter` by Microsoft

---

## 4. Install Git

1. Go to https://git-scm.com/
2. Download and Install.
3. Keep all defaults - Next > Next > Install.

**Verify:**
```bash
git --version
```

---

## 5. Install Microsoft Terminal

1. Open **Microsoft Store**
2. Search `Windows Terminal`
3. Install.

> From now on, use **Windows Terminal**, not CMD.

---

## 6. Install UV Package

1. Open **Windows Terminal > PowerShell**
2. Run:

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"

# OR

irm https://astral.sh/uv/install.ps1 | iex
```

3. **Close and Reopen Terminal** after install, otherwise `uv` will not be recognized.

**Verify:**
```bash
uv --version
```

---

## 7. Create Accounts

### A. GitHub Account
1. Go to https://github.com/
2. Sign Up.

### B. Groq Cloud - Main LLM
1. Go to https://console.groq.com/
2. Sign Up with Google.
3. In left sidebar, click **API Keys**.
4. Click **Create API Key**, name it `padho-course`.
5. **COPY THE KEY NOW.** It starts with `gsk_...`
> You cannot see it again. If you lose it, delete it and create a new one.

Save as: `GROQ_API_KEY`

### C. Gemini (Google AI Studio) - Backup LLM
1. Go to https://aistudio.google.com/
2. Click **Get API key**.
3. Sign in with Google.
4. Click **Create API key** > **Create API key in new project**.
5. **COPY THE KEY.** It starts with `AIza...`

Save as: `GOOGLE_API_KEY`

> Note: In `.env` we call it `GOOGLE_API_KEY`, but it is actually your **Gemini** key.

### D. Qdrant Cloud - Vector DB
1. Go to https://cloud.qdrant.io/
2. Create Account.
3. Create a **Cluster** (Free tier is enough).
4. Copy **Cluster URL** and **API Key**.

Save as: `QDRANT_URL` and `QDRANT_API_KEY`

### E. OpenRouter - For Later Days
1. Go to https://openrouter.ai/
2. Create Account > Keys > Create Key.
3. Copy Key. It starts with `sk-or-...`

Save as: `OPENROUTER_API_KEY`

---

## 8. Create Project Folder + .env File

Open **Windows Terminal** and run:

```bash
cd ~
mkdir learning-ai
cd learning-ai
notepad .env
```

- Click **Yes** to create file.
- Paste this (fill in your actual keys):

```text
# MAIN LLM - Shown in Video + PDF
GROQ_API_KEY=gsk_your_key_here

# BACKUP LLM - Only in PDF, for later
GOOGLE_API_KEY=AIza_your_key_here

# VECTOR DB - Shown in Video + PDF
QDRANT_URL=https://xxxxx.aws.cloud.qdrant.io
QDRANT_API_KEY=your_qdrant_key_here

# FOR LATER - Only in PDF
OPENROUTER_API_KEY=sk-or-your_key_here
```

- Save: `Ctrl + S`, Close Notepad.

### IMPORTANT: Create .gitignore (Do Not Skip)

This stops your secret keys from going public on GitHub.

```bash
notepad .gitignore
```

Paste this and save:

```text
.env
__pycache__/
.venv/
```

---

## 9. Final Verification - Day 1 Complete Checklist

Run these one by one in Windows Terminal. All should show a version:

```bash
python --version
git --version
uv --version
code --version
```

- [ ] Python installed + Added to PATH
- [ ] VS Code installed + 3 Extensions installed
- [ ] Git installed
- [ ] Windows Terminal installed
- [ ] UV installed + Terminal restarted
- [ ] GitHub account created
- [ ] Groq API Key copied
- [ ] Gemini / Google API Key copied
- [ ] Qdrant Cluster + URL + API Key copied
- [ ] OpenRouter API Key copied (for later)
- [ ] `learning-ai` folder created
- [ ] `.env` file created and saved
- [ ] `.gitignore` file created

> If all ticks are done, Day 1 is complete. You are ready for Day 2.

---

## Common Mistakes

1. **Forgot to tick Add to PATH** for Python / VS Code -> Re-install and tick it.
2. **`uv` not recognized** -> You did not close and reopen Terminal after install.
3. **`%USERNAME%` not working** -> Use `cd ~` in PowerShell, not `cd C:\Users\%USERNAME%`.
4. **Groq key lost** -> It shows only once. Delete and create a new one.
5. **Pushing `.env` to GitHub** -> Always keep `.gitignore` with `.env` inside.


- Visit [Setup Guide](./AI%20Course%20Setup.pdf) for more details


# Day 2 - Your first LLM call & understand response

