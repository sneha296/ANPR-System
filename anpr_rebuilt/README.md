# 🚗 ANPR System — Rebuilt

Automatic Number Plate Recognition · YOLOv11 + EasyOCR + Flask

---

## 📁 Project Structure

```
anpr_system/
├── app.py                    ← Flask routes (all pages + API)
├── database.py               ← SQLite helpers (users + detections)
├── detector.py               ← YOLOv11 + Haar + contour detection
├── ocr.py                    ← EasyOCR text extraction
├── license_plate_detector.pt ← Pre-trained YOLOv11 plate model
├── anpr.db                   ← SQLite database (auto-created)
├── requirements.txt
├── templates/
│   ├── base.html             ← Shared layout, nav, footer, toast
│   ├── index.html            ← Landing/About hero page
│   ├── login.html            ← Login form
│   ├── register.html         ← Registration form
│   ├── detect.html           ← Image + video detection interface
│   ├── dashboard.html        ← Logged-in user stats + actions
│   └── records.html          ← Detection history table
└── static/
    └── uploads/              ← (unused — results returned as base64)
```

---

## ⚡ How to Run

### 1 · Clone / unzip and enter folder
```bash
cd anpr_system
```

### 2 · Create virtual environment
```bash
python -m venv venv
source venv/bin/activate       # Windows: venv\Scripts\activate
```

### 3 · Install dependencies
```bash
pip install -r requirements.txt
```
> First run downloads ~100 MB of EasyOCR + YOLO weights automatically.

### 4 · Start the server
```bash
python app.py
```
or
```bash
flask run
```

Open **http://localhost:5000** in your browser.

---

## 📄 File Descriptions

| File | Purpose |
|------|---------|
| `app.py` | Main Flask application. Defines all URL routes, handles file uploads, calls detector/OCR/DB functions, renders templates |
| `database.py` | Pure SQLite helpers — `init_db`, `register_user`, `login_user`, `save_plate`, `get_all`, `delete_by_id`, `get_stats` etc. |
| `detector.py` | Loads the YOLOv11 license plate model, runs inference, falls back to Haar cascade then contour detection, returns annotated frame + crops |
| `ocr.py` | Lazy-loads EasyOCR reader, calls `readtext`, cleans output with regex, applies Indian plate OCR correction |
| `license_plate_detector.pt` | Fine-tuned YOLOv11 model weights for license plate detection |
| `templates/base.html` | Shared HTML shell: Google Fonts, CSS design system, navbar, footer, toast notification, tab JS |
| `templates/index.html` | Hero landing page (replaces old /about): animated plate, stats, How It Works, tech stack, CTA band |
| `templates/login.html` | Login form with password toggle |
| `templates/register.html` | Register form with live password strength meter |
| `templates/detect.html` | Detection UI: image + video tabs, drag-drop upload, annotated result, plate chips with copy |
| `templates/dashboard.html` | User dashboard: stats cards, source breakdown table, quick actions |
| `templates/records.html` | Full records table with search filter, manual add, per-row delete, export CSV |

---

## 🔑 Routes

| Method | URL | Description |
|--------|-----|-------------|
| GET | `/` | Landing page |
| GET | `/detect` | Detection interface |
| GET/POST | `/login` | Login |
| GET/POST | `/register` | Register |
| GET | `/logout` | Clear session |
| GET | `/dashboard` | User dashboard (auth) |
| GET | `/records` | Records table (auth) |
| POST | `/detect/image` | Upload image → JSON result |
| POST | `/detect/video` | Upload video → JSON result |
| POST | `/records/add` | Add manual plate (auth) |
| POST | `/records/delete/<id>` | Delete one record (auth) |
| POST | `/records/delete_all` | Delete all records (auth) |
| GET | `/export/csv` | Download CSV (auth) |
