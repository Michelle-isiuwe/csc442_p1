# 🔬 Microscope Specimen Size Calculator

**CSC 442 — Computational Biology & Interdisciplinary Studies | Project 1**

A production-ready Streamlit web application that calculates the real-life size of a microscope specimen from its observed (measured) size.

---

## 📌 Features

- **Username login** — required before any calculation
- **Specimen image upload** — JPG/PNG, with preview
- **Microscope type dropdown** — auto-selects magnification factor
  - Light Microscope → 40×
  - Electron Microscope → 1000×
  - Stereo Microscope → 20×
  - Digital Microscope → 200×
- **Unit selection** — nm, µm, mm, cm, m (input & output independently)
- **Formula breakdown** — step-by-step explanation of every calculation
- **SQLite database** — stores username, image, microscope type, sizes, units, timestamp
- **Record management** — view, search, delete individual or all records
- **CSV export** — download all records

---

## 🛠️ Installation & Local Setup

### 1. Clone / unzip the project

```bash
unzip project1_microscope_calculator.zip
cd project1_microscope_calculator
```

### 2. Create a virtual environment (optional but recommended)

```bash
python3 -m venv venv
source venv/bin/activate        # macOS / Linux
venv\Scripts\activate           # Windows
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the app

```bash
streamlit run app.py
```

The app opens at **http://localhost:8501** by default.

---

## 🗄️ SQLite Setup

The database (`database/microscope.db`) is created **automatically** on first run. No manual setup is needed.

---

## ☁️ Streamlit Community Cloud Deployment

1. Push the project folder to a **public GitHub repository**.
2. Go to [share.streamlit.io](https://share.streamlit.io) and sign in.
3. Click **"New app"**, select your repository, branch, and set the main file path to `app.py`.
4. Click **"Deploy"**.

> **Note:** Streamlit Community Cloud uses an **ephemeral filesystem**, meaning the SQLite database resets on each restart. For persistent storage in production, replace SQLite with a cloud database (e.g., PlanetScale, Supabase, or Streamlit's built-in `st.connection`).

---

## 📁 Folder Structure

```
project1_microscope_calculator/
├── app.py                   # Main Streamlit application
├── requirements.txt
├── README.md
├── .streamlit/
│   └── config.toml          # Theme & server settings
├── database/
│   ├── __init__.py
│   └── db.py                # SQLite init, CRUD operations
├── modules/
│   ├── __init__.py
│   └── calculator.py        # Core formula, unit conversion, explanation builder
├── utils/
│   ├── __init__.py
│   └── helpers.py           # Image saving, CSV export, input validation
├── uploads/                 # Uploaded specimen images (auto-created)
├── assets/                  # Static assets (icons, etc.)
└── tests/
    └── __init__.py
```

---

## 🧮 Core Formula

```
Real Size = Measured Size (mm) ÷ Magnification Factor
```

---

## 📸 Example Screenshots

> *(Add screenshots here after first run.)*

---

## 📄 License

For academic use only — CSC 442, Department of Computer Science.
