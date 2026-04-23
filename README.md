# 🏛️ SnapFixit — Smart Civic Issue Reporting

> Report city problems in seconds. No forms. No friction.

We’ve all been there — you hit a massive pothole or see a broken pipe flooding the sidewalk.
You want to report it… but the city website feels stuck in 1998.

**SnapFixit fixes that.**

📸 Snap a photo → 🤖 AI understands the issue → 🏙️ City gets a clean, prioritized ticket

---

## ✨ Why SnapFixit is Different

This isn’t just another “upload form”.

### 🧠 Smart Duplicate Detection

Using **Perceptual Hashing (pHash)**, we detect when multiple people report the same issue.

➡️ 50 reports = **1 high-priority ticket**, not spam

---

### 🔎 Fuzzy Text Matching

Powered by **RapidFuzz**, we handle messy input:

* "pot hole"
* "pothol"
* voice-to-text errors

✅ All correctly categorized

---

### ⚡ AI Auto-Triage

The moment an image is uploaded:

* Suggests issue category (Road Hazard, Vandalism, etc.)
* Generates a description
* Prepares a ready-to-send report

---

### 🗳️ Community Prioritization

Think **Reddit, but for city issues**

* Browse issues on a map
* Upvote what matters
* Cities see what needs attention *now*

---

## 👥 Three Users, One Platform

### 🚶 Citizen

* Snap & report in seconds
* Add voice notes
* Track issue status

### 🚧 City Worker

* Clear task list
* Location-based routing
* Know what tools are needed

### 📊 Admin

* Analytics dashboard
* Resolution times
* Hotspot detection
* Resource planning

---

## 🛠️ Tech Stack

* **Backend:** FastAPI (Python)
* **Database:** SQLite + SQLAlchemy
* **Frontend:** HTML5, Bootstrap 5, Vanilla JS
* **AI Tools:** Pillow, ImageHash, RapidFuzz
* **Security:** passlib + bcrypt

Lightweight. Fast. Easy to run anywhere.

---

## 🚀 Run Locally (60 seconds)

```bash
git clone https://github.com/yourusername/snapfixit-app.git
cd backend
pip install -r requirements.txt
uvicorn app.main:app --reload
```

API → http://localhost:8000
Health check → `/health`

Frontend:

* Open `frontend/index.html`
* Or use VS Code Live Server

---

## 🗺️ Roadmap

* [ ] Google Maps API integration (precise geolocation)
* [ ] Push notifications ("Your issue is fixed!")
* [ ] 🏆 Civic Hero leaderboard

---

## 🤝 Contributing

PRs are welcome. Ideas are welcome.
Let’s make cities actually responsive.

---

## 💡 Vision

Make reporting city issues as easy as posting on social media.

---

⭐ If you like this project, consider starring it!
