🏛️ SnapFixit: Smart Civic Issue Reporting

We’ve all been there: you hit a massive pothole on your way to work, or notice a broken pipe flooding the sidewalk. You want to report it, but the city's website looks like it was built in 1998 and requires a 10-page form.

SnapFixit changes that. We built a platform that bridges the gap between frustrated citizens and city maintenance teams. You snap a photo, our AI figures out what the problem is, and the city gets a grouped, prioritized ticket. Simple.

✨ The "Secret Sauce" (Why this isn't just another form app)
Let’s be honest, anyone can build a form to upload an image. Here is how we made SnapFixit actually smart:

Duplicate Detection via pHash: What happens if 50 angry neighbors take a picture of the same fallen tree? Instead of flooding the city workers with 50 separate tickets, our backend uses Perceptual Hashing (pHash) to analyze the visual fingerprint of the images. It automatically detects and groups duplicate reports into a single high-priority issue.

Fuzzy Text Matching: We use RapidFuzz in the background so even if a user types "pot hole", "pothol", or uses voice-to-text that mishears them, the system correctly categorizes it.

AI Auto-Triage: The moment an image hits our FastAPI backend, our image processing pipeline kicks in to suggest the category (e.g., Road Hazard, Vandalism, Infrastructure) and drafts a description.

The "Reddit" of City Maintenance: Not all issues are emergencies. Citizens can browse a map of local issues and upvote them. City admins get a dashboard showing exactly what the community cares about most.

🛠️ What's Under the Hood?
We kept the stack lightweight, blazing fast, and easy to deploy:

Backend: Python with FastAPI (because speed matters).

Database: SQLAlchemy with SQLite (making it super easy for anyone to clone and run locally without setting up Postgres).

Frontend: Clean HTML5, Bootstrap 5, and Vanilla JS. No heavy frameworks—just a snappy, mobile-first web app that loads instantly on a 3G connection.

Brain: Pillow for image handling, ImageHash for the anti-duplication logic, and passlib/bcrypt for rock-solid security.

🚦 Three Experiences in One App
SnapFixit serves three completely different types of users:

The Citizen: Needs a frictionless way to snap a photo, add voice notes, and track if their issue is fixed.

The City Worker: Gets a clean, mobile-friendly interface showing exactly where they need to drive and what tools they need.

The Admin: Looks at the macro-level analytics—resolutions times, trending problem areas, and resource allocation.

💻 Run it Locally in 60 Seconds
Want to see it in action?

Clone it & install dependencies:

Bash
git clone https://github.com/yourusername/snapfixit-app.git
cd backend
pip install -r requirements.txt
Spin up the backend:

Bash
uvicorn app.main:app --reload
The API will be live at http://localhost:8000. You can check the health at /health.

Launch the frontend:
Open frontend/index.html using VS Code Live Server or just double-click it.

🤝 Roadmap & Contributing
We're actively building this out! If you want to jump in, here's what we are tackling next:

[ ] Integrating Google Maps API for pinpoint precise geocoding.

[ ] Push notifications to tell citizens "Hey, your pothole just got fixed!"

[ ] A gamified "Civic Hero" leaderboard to reward users who consistently report real issues.

Feel free to open an issue or submit a PR. Let's build better cities together! 🏙️🚀
