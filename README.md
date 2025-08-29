

# 🪄 Invisibility Cloak using OpenCV

This project is a fun **Computer Vision application** inspired by the Harry Potter “Invisibility Cloak.”
It uses **OpenCV** and **NumPy** to detect a red-colored cloak in real time and replaces it with the background, making the cloak appear invisible.

---

## 🚀 Features

* Detects **red color cloak** using HSV color space.
* Replaces cloak area with **captured background** to simulate invisibility.
* Supports **real-time video processing** using webcam.
* Option to **re-capture background** if lighting changes.
* Debug mode to visualize the cloak mask.

---

## 📂 Project Structure

```
📁 Invisibility-Cloak
 ┣ 📜 cloak.py          # Main Python script
 ┣ 📜 README.md         # Documentation
```

---

## ⚙️ Requirements

Make sure you have the following installed:

* Python 3.7+
* [OpenCV](https://pypi.org/project/opencv-python/)
* NumPy

Install dependencies:

```bash
pip install opencv-python numpy
```

---

## ▶️ How to Run

1. Clone this repository:

   ```bash
   git clone https://github.com/your-username/Invisibility-Cloak.git
   cd Invisibility-Cloak
   ```
2. Run the script:

   ```bash
   python cloak.py
   ```
3. Steps to use:

   * Stay still while the background is being captured.
   * Wear a **red-colored cloth/cloak**.
   * Watch it disappear! 🪄

---

## 🎮 Controls

* **ESC** → Exit program
* **b** → Re-capture background

---

## 🧠 How it Works

1. Captures a still **background frame**.
2. Converts each frame to **HSV color space**.
3. Detects red cloak using **two HSV ranges** (since red wraps around HSV spectrum).
4. Creates a **mask** of red regions and replaces them with background pixels.
5. Displays the combined output in real time.

---

## 📝 Future Improvements

* Support for different cloak colors.
* More robust background capture in dynamic lighting.
* Add option to record invisibility effect video.

---

## 🙌 Credits

Developed by AVINASH RAJ
Inspired by Harry Potter 🧙‍♂️

---

