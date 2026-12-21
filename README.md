# Student Management Web Application

A beginner-friendly Python web application built with **Flask** and **SQLite**. It lets you add, view, search, edit and delete student records.

## Features
- Dashboard showing total student count
- Add a student with name, email, course and phone
- View all student records
- Search by name, email or course
- Edit student information
- Delete student records
- SQLite database is created automatically

## Requirements
- Python 3.9 or newer
- Visual Studio Code
- Internet connection for the first-time Flask installation

## Run in VS Code (Windows)
1. Extract the ZIP file.
2. Open the extracted `student_management_web_app` folder in VS Code.
3. Open **Terminal → New Terminal**.
4. Create a virtual environment:

   ```bash
   py -m venv .venv
   .venv\Scripts\activate
   ```

5. Install Flask:

   ```bash
   pip install -r requirements.txt
   ```

6. Start the application:

   ```bash
   python app.py
   ```

7. Open this address in your browser:

   `http://127.0.0.1:5000`

## Run on Ubuntu / Linux
```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python app.py
```
Then open `http://127.0.0.1:5000` in your browser.

## Upload to GitHub
1. Create a new repository on GitHub.
2. Open this project folder in VS Code.
3. Run these commands in the terminal:

   ```bash
   git init
   git add .
   git commit -m "Add Student Management Flask Web App"
   git branch -M main
   git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
   git push -u origin main
   ```

Replace the example GitHub URL with your repository URL.

## Project structure
```text
student_management_web_app/
├── app.py
├── requirements.txt
├── README.md
├── .gitignore
├── templates/
│   ├── base.html
│   ├── index.html
│   └── form.html
└── static/
    └── style.css
```

## Database
The app creates `students.db` automatically the first time it runs. This local database file is excluded from GitHub using `.gitignore`.

## Note
This is an educational project for local development. Before deploying it publicly, configure a strong secret key, add authentication and use production deployment settings.
