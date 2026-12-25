Blood Bank Management System

A web-based Blood Bank Management System developed using Python, Flask, and SQLite. The application helps manage blood donors, donations, blood requests, blood inventory, and user activities through a simple and user-friendly interface.

📌 Project Overview

The Blood Bank Management System is designed to simplify blood bank operations by maintaining donor information, recording blood donations, managing blood stock, and handling blood requests.

It provides separate dashboards for Admin, Staff, Donors, and Requesters to support organized management of blood bank activities.

🎯 Objectives

- Maintain donor information and records.
- Manage blood donations and blood inventory.
- Allow users to submit blood requests.
- Help staff manage and process blood requests.
- Provide role-based access to different users.
- Generate donation and inventory reports.
- Improve the efficiency of blood bank operations.

✨ Features

- User authentication and login.
- Role-based dashboards for Admin, Staff, Donors, and Requesters.
- Donor registration and profile management.
- Donation recording and donation receipts.
- Blood request creation and management.
- Blood issuing and inventory management.
- Donor and requester information management.
- Password change functionality.
- Reports for donations and blood stock.
- User management for administrators.

🛠️ Technologies Used

Technology| Purpose
Python| Backend programming
Flask| Web application framework
SQLite| Database management
HTML| Web page structure
CSS| Styling
JavaScript| Frontend functionality
Flask-Login| User authentication
ReportLab| PDF report generation

📂 Project Structure

blood_bank/
│
├── bb.py
├── blood_bank.db
├── requirements.txt
├── README.md
│
├── templates/
│   ├── base.html
│   ├── dashboard.html
│   ├── login.html
│   ├── donor_dashboard.html
│   ├── staff_dashboard.html
│   ├── requester_dashboard.html
│   ├── register_donor.html
│   ├── record_donation.html
│   ├── create_request.html
│   └── ... other HTML templates
│
└── static/
    ├── css/
    │   └── style.css
    ├── js/
    │   └── app.js
    ├── images/
    └── uploads/

⚙️ Installation and Setup

1. Clone the Repository

git clone https://github.com/syed-azkar/blood_bank.git

2. Open the Project Folder

cd blood_bank

3. Create a Virtual Environment

python -m venv venv

4. Activate the Virtual Environment

Windows:

venv\Scripts\activate

5. Install Dependencies

pip install -r requirements.txt

6. Run the Application

python bb.py

Open your browser and visit:

http://127.0.0.1:5000/

🗄️ Database

The application uses SQLite for storing and managing blood bank information, including donor details, donation records, blood requests, and user information.

🔮 Future Enhancements

- Online blood donor search.
- Email and SMS notifications.
- Real-time blood stock updates.
- Improved security and data protection.
- Mobile-friendly application interface.
- Integration with hospitals and blood banks.

🎓 Academic Project

Project Name: Blood Bank Management System
Developed By: Syed Azkar Ahmed Hussieni Chagan
Department: Computer Science and Engineering
College: Jain College of Engineering and Technology, Hubballi

📄 License

This project is developed for educational and academic purposes.