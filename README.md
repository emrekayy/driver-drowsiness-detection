<h1 align="center">👁️ Driver Drowsiness Detection System</h1>

<p align="center">
Real-time driver fatigue detection using computer vision
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-Intermediate-blue?style=for-the-badge&logo=python"/>
  <img src="https://img.shields.io/badge/OpenCV-ComputerVision-orange?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Status-Ongoing-yellow?style=for-the-badge"/>
</p>

---

🚀 This project simulates a real-time driver fatigue detection system used in intelligent transportation systems.

---

## 📌 Overview

This project focuses on detecting driver drowsiness using computer vision techniques in real-time.

---

## ⚡ Features

* Face detection
* Eye tracking
* Real-time video processing
* Fatigue alert system

---

## 🛠️ Tech Stack

* Python
* OpenCV
* Haar Cascade
* (Planned: Deep Learning)

---

## 🚀 How it works

1. Capture video from webcam
2. Detect face using Haar Cascade
3. Track eye region
4. Analyze eye closure / fatigue
5. Trigger alert

---

## 📊 Example

```python
import cv2

face_cascade = cv2.CascadeClassifier(
    cv2.data.haarcascades + "haarcascade_frontalface_default.xml"
)

cap = cv2.VideoCapture(0)

while True:
    ret, frame = cap.read()
    if not ret:
        break

    gray = cv2.cvtColor(frame, cv2.COLOR_BGR2GRAY)
    faces = face_cascade.detectMultiScale(gray, 1.3, 5)

    for (x, y, w, h) in faces:
        cv2.rectangle(frame, (x,y), (x+w,y+h), (255,0,0), 2)

    cv2.imshow("Frame", frame)

    if cv2.waitKey(1) & 0xFF == ord('q'):
        break

cap.release()
cv2.destroyAllWindows()
```

---

## 📈 Future Improvements

* Deep learning (CNN-based eye detection)
* Accuracy improvements
* Mobile integration

---

## 👨‍💻 Author

**Emre Kaya**
Computer Engineering Student
AI & Machine Learning Enthusiast

📫 Contact: [emrekaaya.dev@gmail.com](mailto:emrekaaya.dev@gmail.com)
🔗 LinkedIn: https://www.linkedin.com/in/kaya-emre-ce
🔗 GitHub: https://github.com/emrekayy
