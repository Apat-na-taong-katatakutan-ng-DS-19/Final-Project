# FINAL PROJECT

## HOW TO FETCH

### 1. Clone the Repository

**Option A: Using GitHub Desktop**
1. Open **GitHub Desktop** and go to **File > Clone Repository...**
2. Select `Final-Project` from the **GitHub.com** list (or paste `https://github.com/Apat-na-taong-katatakutan-ng-DS-19/Final-Project.git` under the **URL** tab).
3. Choose a local folder on your computer and click **Clone**.

**Option B: Using the Terminal**
```bash
git clone https://github.com/Apat-na-taong-katatakutan-ng-DS-19/Final-Project.git
cd Final-Project
```

---

### 2. Set Up the Python Environment

Open the `Final-Project` folder in **VS Code**, open the terminal (`` Ctrl + ` ``), and run the following commands:

**Windows (PowerShell):**
```powershell
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```
*(If PowerShell gives a "scripts disabled" error, run `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` first, then activate again.)*

**Mac / Linux:**
```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

---

### 3. Run the Notebook
1. Open `analysis.ipynb` in VS Code.
2. Click **Select Kernel** (top right) and choose the **`.venv`** Python environment.
3. Run the cells from top to bottom (`Shift + Enter`).

---

### 4. Pulling Future Updates
Before starting any work, always grab the latest changes from GitHub:
* **GitHub Desktop:** Click **Fetch origin**, then **Pull origin**.
* **Terminal:** Run `git pull` inside the `Final-Project` folder.

## Run on Your Phone (Google Colab)

No GitHub account or installation needed—just tap the button or link below using any web browser on your phone:

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Apat-na-taong-katatakutan-ng-DS-19/Final-Project/blob/main/analysis.ipynb)

**Direct Link:** `https://colab.research.google.com/github/Apat-na-taong-katatakutan-ng-DS-19/Final-Project/blob/main/analysis.ipynb`

### Steps to Run:
1. Tap the **Open in Colab** badge or direct link above.
2. Sign in with your **Google / Gmail account** if prompted.
3. Tap the **Menu (`☰`)** at the top-left (or **Runtime** on desktop) and select **Run all**.
4. Tap **Run anyway** if a warning pops up saying the notebook was not authored by Google.
5. Scroll down to view all tables, charts, and results.
