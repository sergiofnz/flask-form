Job Application Flask Web App

A clean and user-friendly Job Application web application built with Flask, designed to collect applicant information, store it securely in a database, and send a confirmation email upon successful submission.

This project demonstrates best practices in backend development with Flask, form handling, database integration, and email notifications, all wrapped in a modern and responsive UI.

🚀 Features

📄 Job application form with validation

🗄️ SQLite database to store submitted applications

✉️ Automatic email confirmation sent to the applicant

🔔 Flash messages for clear user feedback

🎨 Modern and responsive UI built with Bootstrap 5

🔐 Secure configuration using Flask’s secret key

🛠️ Technologies Used

Python

Flask

Flask-SQLAlchemy

Flask-Mail

SQLite

HTML5

Bootstrap 5

📋 Application Workflow

The user fills out the job application form.

The form data is validated and submitted.

The application is saved to a SQLite database.

A confirmation email is automatically sent to the applicant.

A success message is displayed on the screen.


⚙️ Setup & Installation

Clone the repository

git clone https://github.com/sergiofnz/flask-form.git
cd flask-form


Create and activate a virtual environment

python -m venv venv
venv\Scripts\activate   # Windows
source venv/bin/activate # macOS/Linux


Install dependencies

pip install flask flask-sqlalchemy flask-mail


Run the application

python app.py


Open your browser and visit:

http://127.0.0.1:5001

🔒 Email Configuration

This app uses Gmail SMTP to send confirmation emails.
Make sure to:

Enable App Passwords in your Google account

Store sensitive credentials securely (environment variables recommended for production)

📈 Possible Improvements

Add authentication for administrators

Implement form input sanitization and stronger validation

Use environment variables for configuration

Deploy to a cloud platform (Render, Railway, Heroku, etc.)

Add an admin dashboard to view applications

👤 Author

Sergio Fernandez
Software Developer | Python & Web Applications

Feel free to connect or reach out for collaboration opportunities.