# SilentTalk – An Inclusive Communication Platform

<p align="center">
  <img src="https://img.shields.io/badge/React-Vite-61DAFB?logo=react" />
  <img src="https://img.shields.io/badge/Flask-Python-black?logo=flask" />
  <img src="https://img.shields.io/badge/WebRTC-Video%20Calling-blue" />
  <img src="https://img.shields.io/badge/MediaPipe-Hand%20Tracking-green" />
  <img src="https://img.shields.io/badge/Socket.IO-Real%20Time-orange" />
  <img src="https://img.shields.io/badge/SQLite-Database-blue" />
  <img src="https://img.shields.io/badge/License-MIT-success" />
</p>

## 📖 About

SilentTalk is an inclusive communication platform designed to reduce communication barriers between speech-impaired, hearing-impaired, and hearing users.

The platform combines multiple accessibility features into a single browser-based application, allowing users to communicate using:

- Sign Language Recognition
- Text-to-Speech
- Real-time Messaging
- WebRTC Video Calling

Unlike many assistive solutions, SilentTalk runs directly in the browser and only requires a webcam—no specialized hardware is needed.

---

## 🌐 Live Demo

**Website**

https://verynewvideocall-4.onrender.com/

---

## ✨ Features

### 🎥 Real-time Video Calling
- Peer-to-peer WebRTC communication
- Secure encrypted connection
- Room-based calling
- STUN + TURN support

### ✋ Sign Language Recognition
- MediaPipe Hands
- Detects hand landmarks in real time
- Converts ASL gestures into text

### 🔊 Text-to-Speech
- Browser Speech API
- Converts recognized text into speech
- Improves accessibility for speech-impaired users

### 💬 Live Chat
- Instant messaging
- Socket.IO real-time communication

### 🌍 Browser-Based Platform
- No installation required
- Works on desktop browsers
- Webcam-based interaction

---

# 🏗 Architecture

```
                React + Vite
                     │
          Socket.IO / REST API
                     │
             Flask Backend
                     │
                SQLite Database
                     │
      WebRTC + MediaPipe + Web Speech API
```

---

# 🛠 Tech Stack

## Frontend

- React.js
- Vite
- JavaScript
- SCSS Modules

## Backend

- Flask
- Python

## Database

- SQLite

## Real-Time Technologies

- WebRTC
- Socket.IO

## Machine Learning

- Google MediaPipe Hands

## Browser APIs

- Web Speech API
- getUserMedia API

## Tools

- Git
- GitHub
- VS Code

---

# 🚀 Getting Started

## Clone Repository

```bash
git clone https://github.com/YOUR_USERNAME/SilentTalk.git
```

```bash
cd SilentTalk
```

---

## Frontend

```bash
npm install
```

```bash
npm run dev
```

---

## Backend

```bash
cd backend
```

```bash
pip install -r requirements.txt
```

```bash
python app.py
```

---

# 📂 Project Structure

```
SilentTalk/

│
├── frontend/
│   ├── src/
│   ├── components/
│   ├── pages/
│   └── assets/
│
├── backend/
│   ├── app.py
│   ├── routes/
│   ├── database/
│   └── utils/
│
├── public/
│
├── README.md
│
└── package.json
```

---

# 📸 Screenshots

> Add screenshots here

- Home Page
- Video Call
- Sign Recognition
- Chat Module
- Text to Speech

---

# 🎯 Future Improvements

- Indian Sign Language (ISL)
- Better Gesture Recognition Accuracy
- Mobile Application
- Offline Support
- Multilingual Support
- Cloud Synchronization
- Live Subtitles
- Enhanced Security

---

# 👨‍💻 Authors

**Zahid Shaikh**

LinkedIn

https://linkedin.com/in/akazahidraza

---

# 🙏 Acknowledgements

Special thanks to

- Somaiya Vidyavihar University
- Department of Information Technology
- Project Guides
- React Team
- Flask Community
- Google MediaPipe
- WebRTC Community

---

# ⭐ Support

If you like this project,

⭐ Star this repository

It helps others discover the project and motivates further development.
