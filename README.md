# 🎓 SmartClass – AI Powered Attendance System

SmartClass is an intelligent attendance management platform that leverages **Computer Vision**, **Voice Biometrics**, and **Cloud Infrastructure** to automate classroom attendance with speed and accuracy.

The system enables educators to mark attendance using either:

- 📸 Face Recognition
- 🎙️ Voice Recognition
- 📱 QR-based Student Enrollment

---

## 🚀 Live Demo

### Landing Page
https://smartclass-landing-page-three.vercel.app/

### Attendance Platform
https://smartclass-mains.streamlit.app/

---

## ✨ Features

### 📸 AI Face Attendance
- Detects and recognizes students from a classroom image.
- Uses facial embeddings for accurate identification.
- Eliminates manual attendance processes.

### 🎙️ Voice Attendance
- Students respond sequentially with a voice sample.
- AI compares voice embeddings against registered profiles.
- Supports real-time voice verification.

### 📱 QR-Based Enrollment
- Teachers generate course-specific QR codes.
- Students join courses instantly.
- No manual registration required.

### 📊 Attendance Dashboard
- Manage subjects and student rosters.
- View attendance records.
- Track attendance trends over time.

### ☁️ Cloud Database
- Secure storage using Supabase.
- Real-time synchronization.
- Centralized attendance records.

---

## 🏗️ System Workflow

### Teacher Journey

1. Secure Login
2. Access Dashboard
3. Create Course
4. Register Students
5. Face Attendance
6. Voice Attendance
7. View Attendance Reports

### Student Journey

1. Join Course via QR Code
2. Register Face ID
3. Register Voice ID
4. Mark Attendance
5. Monitor Attendance Statistics

---

## 🛠️ Tech Stack

### Frontend
- HTML5
- CSS3
- Streamlit
- Flask

### Backend
- Flask
- Python

### Computer Vision
- Face Recognition
- Dlib

### Voice Biometrics
- Resemblyzer
- Librosa

### Database
- Supabase

---

## 📂 Project Structure

```text
SmartClass/
│
├── static/
│   ├── css/
│   │   └── style.css
│   ├── images/
│   └── js/
│
├── templates/
│   └── index.html
│
├── app.py
├── requirements.txt
└── README.md
```

---




## 🔒 Security

SmartClass follows modern authentication and cloud security practices:

- Secure user authentication
- Encrypted cloud storage
- Protected biometric embeddings
- Controlled database access

---
