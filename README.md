# 🚀 Innovators – Smart Student Learning Platform

Innovators is a modern web-based platform that helps students **learn, share, and grow** by providing access to notes, lectures, and previous year questions (PYQs) in one place.

---

## 📌 Features

### 🔐 Authentication
- Email & Password Login
- Google Sign-In (Firebase)
- Secure user access

### 📚 Study Resources
- Notes
- Lectures
- Previous Year Questions (PYQs)

### 📤 Upload System
- Upload notes or PYQs
- Files stored using Firebase Storage
- Data stored in Firestore Database
- Default status: Pending

### 📁 My Uploads
- View uploaded files
- Track status:
  - Approved
  - Pending
  - Rejected

### 📥 Downloads
- Access uploaded study materials
- View/download files easily

### 👤 Profile
- Basic user information
- Logout functionality

---

## 🛠️ Tech Stack

- HTML5
- CSS3
- JavaScript (ES6)
- Firebase Authentication
- Firebase Firestore
- Firebase Storage

---

## 📁 Project Structure

innovators/
│── index.html  
│── login.html  
│── register.html  
│── dashboard.html  
│── upload.html  
│── myuploads.html  
│── downloads.html  
│── lectures.html  
│── notes.html  
│── pyq.html  
│── profile.html  

css/  
└── style.css  

js/  
├── firebase.js  
└── script.js  

assets/  
└── logo.jpg  

---

## ⚙️ Setup Instructions

1. Clone the repository:
git clone https://github.com/your-username/innovators.git

2. Open the project folder:
cd innovators

3. Create Firebase project and enable:
- Authentication (Email + Google)
- Firestore Database
- Storage

4. Add Firebase config in `js/firebase.js`:

const firebaseConfig = {
  apiKey: "YOUR_KEY",
  authDomain: "YOUR_DOMAIN",
  projectId: "YOUR_ID",
  storageBucket: "YOUR_BUCKET",
  appId: "YOUR_APP_ID"
};

5. Run the project:
Open index.html in browser

---

## 🔒 Security Note

For development:
allow read, write: if true;

(Use proper rules in production)

---

## 🎯 Objective

To create a centralized platform where students can:
- Access study materials
- Share resources
- Improve learning efficiency

---

## 💡 Future Enhancements

- Admin panel for approval/rejection
- Search and filter system
- User dashboard analytics
- Dark mode

---

## 👩‍💻 Developed By

Innovators Project  
(Student Learning Platform)

---

## ⭐ Support

If you like this project:
- Star this repository
- Share with others
