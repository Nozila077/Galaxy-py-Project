# Galaxy-py-Project
# 🌌 Galaxy Generator

A beautiful spiral galaxy visualization created using Python's built-in **Turtle Graphics** module.

This project generates a colorful galaxy with glowing stars, spiral arms, cosmic dust, and a bright central core. It uses random positioning and HSV color manipulation to create a unique space-inspired visual effect.

## ✨ Features

- 🌟 Randomly generated background stars.
- 💫 Colorful spiral galaxy arms.
- 🌌 Thousands of cosmic dust particles.
- ☀️ Bright glowing galaxy center.
- 🎨 Dynamic colors using the HSV color model.
- 🐍 Built entirely with Python.

## 🛠️ Technologies Used

- **Python 3** – Main programming language.
- **Turtle** – Graphics and drawing.
- **Math** – Mathematical calculations and coordinates.
- **Random** – Random particle positioning.
- **Colorsys** – Color generation and HSV conversion.

## 📂 Project Structure

```text
Galaxy-Generator/
│
├── galaxy.py
└── README.md
```

## 🚀 Getting Started

### 1. Requirements

Make sure Python 3 is installed on your computer.

No external Python packages are required.

### 2. Clone the Repository

```bash
git clone https://github.com/your-username/galaxy-generator.git
```

### 3. Open the Project

```bash
cd galaxy-generator
```

### 4. Run the Program

```bash
python galaxy.py
```

A Turtle Graphics window will open and display your galaxy!

## 🧠 How It Works

The program uses several functions to generate different parts of the galaxy:

| Function | Description |
|---|---|
| `glow()` | Generates colors using HSV. |
| `place()` | Positions particles using rotated coordinates. |
| `stars()` | Draws background stars. |
| `dust()` | Creates cosmic dust particles. |
| `arms()` | Generates spiral galaxy arms. |
| `core()` | Creates the bright central region. |
| `sparkle()` | Adds bright stars and sparkling effects. |

## 🎨 Customization

You can experiment with different values to change the galaxy:

- `screen.bgcolor()` – Change the background color.
- `arms(900)` – Change the number of particles in the spiral arms.
- `TILT = 0.45` – Adjust the galaxy's rotation.
- `random.seed(7)` – Change the random seed to generate a different arrangement.

## 📸 Preview

*Run `galaxy.py` to see your own colorful galaxy visualization!*

## 👩‍💻 Author

Created as a Python graphics and creative coding project.

## 📜 License

This project is open-source and available for educational and personal use.
