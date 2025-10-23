# UrbanQuill-Online-Notes-Website

The **Online Notes** project is a dynamic web application that allows users to create, manage, and securely store personal notes online. It is built using **PHP**, **MySQL**, **AJAX**, **HTML/CSS**, and **Bootstrap**, offering a smooth and interactive user experience.

---

## 🚀 Features

### ✅ User Authentication
- Secure user registration and login system
- Email verification to confirm ownership
- Password hashing for enhanced security
- Session-based authentication

### 🗒️ Notes Management
- Create, read, update, and delete (CRUD) notes
- Each note includes:
  - Unique Note ID
  - Associated User ID
  - Note content
  - Timestamp (UNIX time)
- Retrieve and display only logged-in user notes

### ⚡ AJAX Interactions
- Add and edit notes without page reload
- Fast and seamless user experience

### 🎨 User Interface
- Responsive design using **Bootstrap**
- Clean and minimal layout
- Easy note editing panel

### 🛡️ Error Handling & Feedback
- Frontend + backend validation
- Error messages for invalid inputs
- Success messages via AJAX responses

---

## 🛠️ Tech Stack

| Technology | Purpose |
|------------|----------|
| PHP        | Backend logic |
| MySQL      | Database |
| AJAX       | Async note operations |
| HTML & CSS | Structure & styling |
| Bootstrap  | Responsive UI |
| JavaScript | Client-side logic |

---

## 🔧 Installation & Setup

### 1. Clone the Repository
```bash
git clone https://github.com/your-username/online-notes.git
cd online-notes
2. Configure Database
Create a MySQL database:

sql
Copy code
CREATE DATABASE online_notes;
Import tables:

sql
Copy code
users (id, username, email, password, activation_code, status)
notes (id, user_id, content, timestamp)
3. Update Database Credentials
In includes/db.php:

php
Copy code
$host = "localhost";
$user = "root";
$pass = "";
$dbname = "online_notes";
4. Run the App
Place the project in htdocs (XAMPP) or www (WAMP) folder.

Start Apache & MySQL, then visit:

arduino
Copy code
http://localhost/online-notes
🔐 Security
Passwords encrypted with password_hash()

SQL injection prevented using prepared statements

Verified users only after email confirmation

Secure session management

🚧 Future Enhancements
Tags and categories for notes

Rich text editor

Search notes feature

Dark mode

Deployment to live server

