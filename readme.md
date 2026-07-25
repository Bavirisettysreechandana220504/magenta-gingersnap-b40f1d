# Derm Assist

Derm Assist is a Flask + SQLite skincare assistant with registration, login, AI-style image scan analysis, scan history, product suggestions, cart checkout, and a Capacitor Android wrapper.

## Web App Setup

Install Python 3.10 or newer, then run:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
py app.py
```

Open:

```text
http://127.0.0.1:5000
```

The app serves the HTML screens and API from the same Flask server, so old ngrok URLs are not needed for local use.

## Android Sync

After editing any web files, sync them into the Android project:

```powershell
npm run android:sync
```

Then open Android Studio:

```powershell
npm run android:open
```

## Main Files

- `app.py` - Flask API, SQLite tables, image upload, scan analysis, profile and history routes.
- `*.html` - Web screens used by the Flask app.
- `www/` - Synced web assets for Capacitor.
- `android/` - Capacitor Android project.



# 🩺 Derm Assist – AI-Based Skin Disease Prediction System

## 📌 Project Overview

Derm Assist is an AI-powered web application developed to assist users in obtaining a preliminary prediction of skin diseases through image-based analysis. The system enables users to upload skin images, receive disease predictions, explore recommended skincare products, and book appointments with healthcare professionals through an intuitive and responsive interface.

This project was developed as a major academic project during the Bachelor of Computer Applications (BCA) program at REVA University.

---

## ✨ Features

- Secure User Authentication
- AI-Based Skin Disease Prediction
- Image Upload Functionality
- Skincare Product Recommendations
- Doctor Appointment Booking
- Responsive User Interface
- SQLite Database Integration
- Easy Navigation
- User-Friendly Dashboard

---

## 🛠 Technologies Used

### Frontend
- HTML5
- CSS3
- JavaScript

### Backend
- Python
- Flask

### Database
- SQLite

### Tools & Platforms
- Visual Studio Code
- Git
- GitHub
- Netlify

---

## 🎯 Project Objectives

- Provide an easy-to-use platform for preliminary skin disease prediction.
- Improve accessibility to basic dermatology assistance.
- Demonstrate the integration of Artificial Intelligence with web technologies.
- Offer a responsive and user-friendly healthcare application.

---

## 🚀 Live Demo

🌐 **Live Website**

https://magenta-gingersnap-b40f1d.netlify.app/

---

## 📋 Application Modules

- Home Page
- User Registration
- User Login
- Disease Prediction
- Product Recommendation
- Appointment Booking
- Contact Page

---

## 💻 Project Highlights

- AI-assisted skin disease prediction system.
- Responsive design for desktop and mobile devices.
- Secure authentication system.
- Integrated appointment booking feature.
- Product recommendation module.
- Clean and intuitive user interface.
- SQLite database for efficient data management.

---

## 📁 Project Structure

```
Derm-Assist/
│
├── static/
│   ├── css/
│   ├── js/
│   ├── images/
│
├── templates/
│
├── uploads/
│
├── app.py
├── requirements.txt
├── database.db
└── README.md
```

---

## 🎓 Academic Information

**Project Type:** Major Academic Project

**Degree:** Bachelor of Computer Applications (BCA)

**University:** REVA University

**Year:** 2026

---

## 🔗 Connect With Me

**Portfolio**

https://bavirisettysreechandana220504.github.io/My-Portfolio/

**GitHub**

https://github.com/Bavirisettysreechandana220504

**LinkedIn**

www.linkedin.com/in/bavirisetty-sree-chandana-a6093527a

---

## 👩‍💻 Developer

**Bavirisetty Sree Chandana**

Bachelor of Computer Applications (BCA) Graduate

REVA University

Rajampet, Andhra Pradesh, India

---

⭐ If you found this project useful, please consider giving it a star.
