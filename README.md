
# 🐦 Flappy Bird – Java Swing Edition

A lightweight Flappy Bird clone made using **Java** and **Swing**, featuring smooth animations, gravity physics, and rotating pipes. Perfect for learning game development basics in Java!

---

## 🎮 Game Features

* ✅ Bird jump physics (gravity + velocity)
* ✅ Animated bird flap (3-frame sprite animation)
* ✅ Randomly generated top & bottom pipes
* ✅ Scrolling gameplay
* ✅ Clean object-oriented code structure
* ✅ Supports keyboard or mouse controls to jump

---

## 📁 Project Structure

Make sure your project looks like this:

```
FlappyBird/
│
├── src/
│   ├── Main.java
│   ├── Bird.java
│   ├── Pipe.java
│   ├── GamePanel.java
│
└── sprites/
    ├── background-day.png
    ├── base.png
    ├── bluebird-upflap.png
    ├── bluebird-midflap.png
    ├── bluebird-downflap.png
    ├── pipe-green.png
    ├── gameover.png
    └── message.png
```

⚠️ **Important:** File names must match exactly — Java is case-sensitive when loading images!

---

## 🛠️ Requirements

| Tool       | Version                                 |
| ---------- | --------------------------------------- |
| Java JDK   | 8 or higher                             |
| IDE        | IntelliJ / Eclipse / NetBeans / VS Code |
| UI Library | Built-in Java Swing                     |

---

## ▶️ How to Run

### Option 1 – Run in IDE

* Open the project in any Java IDE
* Right-click **Main.java**
* Select ✅ **Run**

### Option 2 – Compile & Run via Terminal

```sh
cd src
javac Main.java
java Main
```

---

## 🎮 Controls

| Key / Action                | Function           |
| --------------------------- | ------------------ |
| Spacebar / Left Mouse Click | Bird jumps upwards |

---

## 🧩 Code Overview

| Class            | Responsibility           |
| ---------------- | ------------------------ |
| `Bird.java`      | Bird physics & animation |
| `Pipe.java`      | Pipe spawning & movement |
| `GamePanel.java` | Game loop + rendering    |
| `Main.java`      | JFrame window setup      |

---

## 🎨 Sprite Assets Included

These sprites provide a polished retro look:

* ✅ Background city
* ✅ Ground/base platform
* ✅ Pipes (top & bottom auto-generated)
* ✅ Bird wing animations (up/mid/down flap)
* ✅ Game Over popup
* ✅ “Get Ready” UI message

All placed under: `sprites/`

---

## 🚀 Future Improvements (Optional)

* Add score system ✅
* Add collision detection ✅
* Restart button
* Difficulty scaling
* Sound effects

---

## 📌 Note

This project is built for **personal and educational** purposes only.

