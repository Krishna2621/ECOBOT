# 🌿 EcoBot — Eco-Friendly AI Shopping Assistant

## ⚡ Quick Start

### Windows
Double-click `start.bat`

### Mac / Linux
```bash
chmod +x start.sh && ./start.sh
```

Then open **http://localhost:3000** in your browser.

---

## 📋 Requirements
- Python 3.8+  →  https://python.org
- Node.js 16+  →  https://nodejs.org

---

## 🗂 Project Structure
```
ecobot/
├── main.py              ← FastAPI backend
├── requirements.txt     ← Python packages
├── .env                 ← API keys (already filled in)
├── .env.local           ← React env (points to localhost:8000)
├── package.json         ← React config
├── start.bat            ← One-click start (Windows)
├── start.sh             ← One-click start (Mac/Linux)
├── public/index.html
└── src/
    ├── App.js
    ├── index.js
    ├── index.css
    └── components/
        ├── AuthForm.js
        ├── Sidebar.js
        ├── ChatArea.js
        ├── ChatMessage.js
        ├── ProductCard.js
        └── WelcomeScreen.js
```

---

## 🔧 Manual Start

**Terminal 1 — Backend:**
```bash
pip install -r requirements.txt
uvicorn main:app --reload --port 8000
```

**Terminal 2 — Frontend:**
```bash
npm install
npm start
```
