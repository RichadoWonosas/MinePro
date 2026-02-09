# Minesweeper Pro

A modern, highly customizable, single-page Minesweeper web application built with **Vue 3** and **Tailwind CSS**. It features a unique global background skin system, a puzzle editor, and secure file import/export capabilities.

## ✨ Features

### 🎮 Gameplay

* **Classic Experience**: Authentic Minesweeper logic, including flags and the "Chord" mechanic (double-click on revealed numbers).

* **First Click Safe**: Guaranteed safety on the first click (Windows-style generation).

* **Difficulty Modes**:

  * Easy (9x9, 10 Mines)

  * Medium (16x16, 40 Mines)

  * Hard (16x30, 99 Mines)

  * **Custom**: Fully configurable dimensions and mine count (with density validation).

* **Visual Feedback**:

  * Red background for manually detonated mines.

  * Yellow background with "X" for incorrectly placed flags when chording.

### 🎨 Customization (Skins)

* **Global Backgrounds**: Upload two separate images:

  * **Covered**: Displayed on unrevealed cells.

  * **Uncovered**: Displayed on revealed cells or upon winning.

* **Perspective Rendering**: Images are applied globally across the grid, not repeated per cell, creating a cohesive visual experience.

* **Save Images**: Download your current game board view as an image.

### 🧩 Puzzle Editor & Sharing

* **Editor Mode**: Manually place "Fixed Mines" to create specific scenarios or patterns.

* **Import/Export**:

  * **.swpb (Skin Pack)**: Share your background configurations.

  * **.swpr (Puzzle)**: Share fixed mine layouts combined with skins.

  * **Encrypted Archives**: Files are zipped and encrypted (AES) to prevent easy tampering (using `fflate`).

## 🛠️ Technology Stack

* **Core**: HTML5, JavaScript (ES6+)

* **Framework**: Vue.js 3 (Composition API via CDN)

* **Styling**: Tailwind CSS (via CDN)

* **Utilities**:

  * `fflate`: For high-performance, encrypted ZIP manipulation.

  * `FileSaver.js`: For client-side file saving.

## 🚀 How to Run

Since this is a **Single File Application**, no build process is required!

1. Simply download the `index.html` file.

2. Open it in any modern web browser (Chrome, Firefox, Edge, Safari).

## 📖 Usage Guide

### Playing

* **Left Click**: Reveal a cell.

* **Right Click**: Flag a suspected mine.

* **Left + Right Click (Chord)**: If a number has the correct amount of flags around it, clicking both buttons opens all surrounding unflagged cells. Be careful! If flags are wrong, you will explode.

### Creating a Puzzle

1. Click **"🛠️ Enter Editor Mode"**.

2. Left-click on cells to place/remove **Fixed Mines** (marked in Red).

3. In the sidebar, click **"Export Puzzle"** to save a `.swpr` file.

4. Share the file with a friend!

### Importing

* Use the **"Import Skin"** or **"Import Puzzle"** buttons in the left sidebar to load `.swpb` or `.swpr` files.

* *Note:* Importing a puzzle or changing difficulty while a puzzle is loaded will trigger a confirmation dialog to prevent accidental data loss.

## 📄 License

This project is open-source and free to use.
