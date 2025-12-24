# Fitness Trainer – Pose Estimation AI Web App

Fitness Trainer is an AI-powered exercise tracking web application that uses pose-estimation to detect workouts in real-time and provide form-based feedback. The application uses Flask + OpenCV + MediaPipe to detect human body joints, recognize exercise motions, and count repetitions automatically.

This repository contains my customized and extended implementation of the project originally open-sourced under MIT License by Yakup Zengin. I further worked on understanding the pose-tracking logic, experimenting with features, UI improvements and refining the exercise feedback workflow as part of my Computer Vision learning journey.

---

## 🚀 Features

- Real-time webcam pose tracking  
- Pose estimation using MediaPipe  
- Detects Squats, Push-ups & Hammer Curls  
- Custom sets & reps  
- Automatic rep counting  
- Basic form guidance  
- Simple web UI  

---

## 🏗 Tech Stack

- Python  
- Flask  
- OpenCV  
- MediaPipe  
- HTML / CSS / JavaScript  

---

## 📂 Project Structure

app.py → Main Flask backend  
templates/ → UI pages  
static/ → assets  
pose_estimation/ → detection logic  
exercises/ → workout modules  
feedback/ → guidance logic  
utils/ → helpers  

---

## 🔧 Installation & Setup

Clone repository  
pip install -r requirements.txt  

Run  
python app.py  



---

## 🎯 Learning Outcome

Through this project I learnt:

✔ AI pose recognition  
✔ Motion & angle-based rep detection  
✔ Flask backend development  
✔ Real-time camera streaming  
✔ UI ↔ backend integration  
✔ Working with open-source licensed projects  

---

## 🙌 Credits & License

Original project author: **Yakup Zengin (MIT License)**  
This repository contains my enhancements & learning-based modifications.

License: MIT (see LICENSE file)

---

## 👤 Developer  
**Shravankumar Patil**  
GitHub: github.com/shravansp007

