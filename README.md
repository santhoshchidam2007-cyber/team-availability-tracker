Team Availability Tracker

Project Overview

Team Availability Tracker is a responsive web application developed using Python Flask, SQLite, HTML, CSS, and JavaScript.

It allows users to view team members and update their availability status. All changes are saved in an SQLite database and remain available even after restarting the server.

Features

- Displays 8 sample team members.
- Shows member names, roles, and email addresses.
- Update availability using toggle buttons.
- Saves availability changes in SQLite.
- Displays the total available members.
- Restores the previous status if an update fails.
- Handles invalid requests with proper error messages.
- Responsive design for desktop and mobile devices.

Technologies Used

- Python
- Flask
- SQLite
- HTML5
- CSS3
- JavaScript
- Fetch API

Project Structure

team-availability-tracker/
│
├── app.py
├── members.json
├── requirements.txt
├── README.md
├── .gitignore
│
├── templates/
│   └── index.html
│
└── static/
    ├── app.js
    └── style.css

Installation and Setup

Step 1: Clone Repository

git clone https://github.com/YOUR-USERNAME/team-availability-tracker.git

Step 2: Open Project Folder

cd team-availability-tracker

Step 3: Install Dependencies

pip install -r requirements.txt

Step 4: Run Application

python app.py

Step 5: Open Browser

http://127.0.0.1:5000

API Endpoints

Method| Endpoint| Description
GET| /members| Get all team members
PATCH| /members/id| Update member availability

Database

SQLite is used to store team member information.

Database fields:

- ID
- Name
- Role
- Email
- Availability

All availability changes are stored permanently.

Testing

The application supports the following tests:

- Availability changes remain after refreshing the page.
- Invalid request bodies return HTTP 400.
- Unknown member IDs return HTTP 404.
- Failed updates restore the previous availability status.
- Available member count matches the displayed cards.

Screenshots

Desktop View

"Desktop Screenshot" (screenshots/desktop.png)

Mobile View

"Mobile Screenshot" (screenshots/mobile.png)

Author

Santhosh C.

Biomedical Engineering Student

Internship Project

VirtualWorks Internship – Task 5

Project: Team Availability Tracker
