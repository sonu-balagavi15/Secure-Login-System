# 🔐 Secure Login System

A **Flask-based Secure Login System** that provides user registration, secure authentication, password hashing, session management, and protection against common security threats such as SQL Injection.

This project was developed as part of the **Thiranex Cyber Security Internship**.

---

# 🚀 Features

* 👤 User Registration
* 🔑 Secure User Login
* 🔒 Password Hashing using **Flask-Bcrypt**
* 💾 SQLite Database
* 🛡️ SQL Injection Protection using Parameterized Queries
* 🔐 Session Management using **Flask-Login**
* 🚪 Secure Logout
* 🎨 Responsive Bootstrap UI

---

# 🛠️ Technologies Used

* Python 3
* Flask
* Flask-Bcrypt
* Flask-Login
* SQLite
* HTML5
* CSS3
* Bootstrap 5

---

# 📂 Project Structure

```text
Secure-Login-System/
│
├── screenshots/
│   ├── home.png
│   ├── register.png
│   ├── login.png
│   └── dashboard.png
│
├── static/
│   └── style.css
│
├── templates/
│   ├── base.html
│   ├── dashboard.html
│   ├── index.html
│   ├── login.html
│   └── register.html
│
├── app.py
├── database.db
├── requirements.txt
├── README.md
├── LICENSE
└── .gitignore
```

---

# ⚙️ Installation

## Clone Repository

```bash
git clone https://github.com/sonu-balagavi15/Secure-Login-System.git
```

## Open Project

```bash
cd Secure-Login-System
```

## Install Requirements

```bash
pip install -r requirements.txt
```

## Run Application

```bash
python app.py
```

Open your browser:

```text
http://127.0.0.1:5000
```

---

# 📱 Application Workflow

```text
Home
   │
   ▼
Register
   │
   ▼
Password Hashing (Bcrypt)
   │
   ▼
SQLite Database
   │
   ▼
Login
   │
   ▼
Session Created
   │
   ▼
Dashboard
   │
   ▼
Logout
```

---

# 🔒 Security Features

* Password hashing using **bcrypt**
* Protection against SQL Injection using parameterized queries
* Secure session management with Flask-Login
* Authentication required to access the dashboard
* Secure logout functionality
* Unique email validation during registration

---

# 📸 Screenshots

## Home Page

![Home](screenshots/home.png)

---

## Register Page

![Register](screenshots/register.png)

---

## Login Page

![Login](screenshots/login.png)

---

## Dashboard

![Dashboard](screenshots/dashboard.png)

---

# 📚 Learning Outcomes

This project helped in understanding:

* User Authentication
* Password Hashing
* Session Management
* Flask Web Development
* SQLite Database Integration
* SQL Injection Prevention
* Cybersecurity Best Practices

---

# 🚀 Future Enhancements

* Two-Factor Authentication (2FA)
* Password Reset via Email
* Email Verification
* Password Strength Meter
* Account Lockout after Multiple Failed Logins
* Admin Dashboard
* User Profile Management
* Remember Me Functionality

---

# 👨‍💻 Author

**Sonu Parashuram Balagavi**

GitHub:
https://github.com/sonu-balagavi15

---

# 📄 License

This project is licensed under the **MIT License**.

---

# ⚠️ Disclaimer

This project is intended for **educational purposes only**. It demonstrates secure authentication practices using Flask and should be further enhanced before deployment in a production environment.

---

⭐ If you found this project useful, consider giving it a **Star** on GitHub.
