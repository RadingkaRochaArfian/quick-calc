# 🧮 Quick Calc - Java Swing Calculator Application

A desktop calculator application built with **Java Swing** using the Model-View-Controller (MVC) architecture. It features mathematical expression evaluation, real-time history tracking, responsive full-screen mode (F11), Microsoft SQL Server integration, and local backup capabilities.

---

## 🛠️ Tech Stack

- **Java 11+** (Core Application)
- **Java Swing & AWT** (GUI Framework & Responsive Split Layout)
- **Gradle** (Build Tool & Dependency Management)
- **Microsoft SQL Server & JDBC** (Database History Management)
- **Dotenv Java** (Environment Configuration)
- **Shunting-Yard Algorithm** (Math Expression Evaluation)

---

## 📋 Key Features

- **Expression Evaluation**: Uses the *Shunting-Yard algorithm* for precise multi-operator calculations.
- **History Panel**: Real-time logging and display of calculation history.
- **Restore Input**: Restore expressions and results directly from history into the active input display.
- **Responsive Fullscreen Mode (F11)**: Dynamically adjusts window width ($1\times$ vs $2\times$ mode) while preserving the height ratio.
- **Offline & Online Storage**: Supports local backup (CSV/JSON) and database synchronization via SQL Server.
- **Database Credential Manager**: Built-in credential configuration dialog.

---

## 📖 Architecture Overview

The project decouples concerns into modular layers:
- **`model`**: Contains `CalculatorModel`, `HistoryModel`, and expression parsing logic.
- **`view`**: Handles `CalculatorView` components and database configuration dialogs.
- **`controller`**: Manages button events, keyboard shortcuts, and layout split states.
- **`repository` & `service`**: Provides data access abstractions for SQL Server and local history backups.

---

## 🖥️ Application Preview

<details>
  <summary><b>🔍 Click to expand/collapse Application Preview</b></summary>

  <br>

  <!-- Rendering / Loading Badge -->
  <p align="center">
    <img src="https://img.shields.io/badge/Status-Rendering%20Preview...-yellow?style=for-the-badge&logo=java" alt="Rendering Status Badge">
  </p>

  <!-- Image Preview Container -->
  <p align="center">
    <img width="800" alt="Quick Calc UI Preview" src="https://github.com/user-attachments/assets/e7d0a2b5-c720-4eb6-b9b8-1b4a94b6c544" />
  </p>

  <p align="center"><i>Main UI preview of Quick Calc with the History Panel active.</i></p>

</details>

---

## 🚀 Getting Started

### 1. Prerequisites
- **JDK 11 - 21**
- **Microsoft SQL Server** *(Optional, required only for online history sync)*.

### 2. Clone & Setup
```bash
git clone https://github.com/Radingka-UB/quick-calc.git
cd quick-calc-main
```

### 3. Environment Configuration (`.env`)
Create or edit the `.env` file in the root directory if connecting to SQL Server:
```env
DB_URL=jdbc:sqlserver://localhost:1433;databaseName=QuickCalcDB;encrypt=false;
DB_USER=sa
DB_PASSWORD=your_password
```

### 4. Build & Run
Run the application using the Gradle Wrapper:

- **Windows**:
  ```cmd
  gradlew.bat run
  ```
- **Linux / macOS**:
  ```bash
  chmod +x gradlew
  ./gradlew run
  ```

---

## 📂 Project Structure

```
quick-calc-main/
├── 📁 backup/                  # Local backup files (history.json, history.csv)
├── 📁 gradle/                  # Gradle Wrapper wrapper files
├── 📄 build.gradle             # Build configuration & dependencies
├── 📄 gradlew / gradlew.bat    # Gradle execution scripts
├── 📄 .env                     # Database environment variables
└── 📁 src/
    └── 📁 main/
        ├── 📁 icons/           # App icons (SVG/PNG)
        └── 📁 java/
            └── 📁 io/github/radingkarochaarfian/quickcalc/
                ├── 📄 QuickCalcApp.java               # Main Entrypoint
                ├── 📁 config/                         # DB Configuration & Providers
                ├── 📁 controller/                     # Event Controllers & Handlers
                ├── 📁 model/                          # Calculator & Evaluator Logic
                ├── 📁 repository/                     # SQL History Repository
                ├── 📁 service/                        # Backup Services
                ├── 📁 util/                           # Utilities & Helper Classes
                └── 📁 view/                           # Swing GUI Components
```
