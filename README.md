# ☕ Tianmi's Cafe – Desktop Simulation Game

A standalone Java desktop time-management simulation game developed for the **Object-Oriented Programming** course. Players manage a cafe counter by preparing and serving randomized beverage and bakery orders within a 45-second round to reach the $300 target revenue before customer patience runs out.

---

## 📋 Functional Requirements & Gameplay Scope
- **3-Screen Navigation (`CardLayout`):** Smooth single-window routing across **Start**, **Game**, and **Result** screens without opening duplicate windows.
- **Randomized Customer & Order Generation:** Dynamically spawns customers with 1–3 randomly selected beverage/bakery items and a live patience indicator.
- **Order Validation & Scoring:** Validates served trays against customer orders (`OrderService`) and calculates earnings, tips, and penalties (`ScoreManager`).
- **Real-Time Timer & Win/Lose Condition:** 45-second countdown timer checking whether total revenue meets the $300 target.
- **Summary Receipt (`ResultPanel`):** Uses `HashMap<String, Integer>` (`itemSalesMap`) to aggregate itemized sales and display total revenue without duplicates.

---

## 🏗️ Object-Oriented Programming (OOP) Architecture
Designed with **Separation of Concerns** between UI panels and game/validation logic:
- **Encapsulation:** Core models (`Order`, `Customer`) keep attributes `private` (e.g., item price, patience, ordered items) with controlled access via getters and constructors.
- **Abstraction & Inheritance:** `ScoreManager` extends the abstract class `BaseScoreManager` to enforce consistent contracts for `processServeSuccess(...)`, `processWrongServePenalty(...)`, and `processCustomerWalkoutPenalty(...)`.
- **Polymorphism & Composition:** `GamePanel` composes `Customer`, `PlatePanel`, `OrderService`, and `ScoreManager` as a central controller, while UI panels override `paintComponent(Graphics g)` and overload `setResult(...)`.

---

## 🧪 Testing & Debugging Highlights (QA Focus)
As part of verification and end-to-end functional testing across all 3 screens:
- **End-to-End Functional Verification:** Tested screen transitions (`Start` → `Game` → `Result` → `TRY AGAIN` / `HOME`), randomized order matching (`1–3` items), countdown timer behavior, and win/loss revenue thresholds (`$300`).
- **State Reset Defect Fixed:** Isolated and fixed a replay state bug where accumulated money from a previous round was not cleared when starting a new game without restarting the application.
- **UI Layout & Boundary Adjustment:** Resolved a component positioning defect where menu icons drifted outside frame boundaries under absolute `(x, y)` coordinates, and structured tray/menu panels with layout managers (`FlowLayout`, `BoxLayout`, `BorderLayout`).

---

## 🖼️ Screenshots

### Start Screen
<img width="854" height="493" alt="Start Screen" src="https://github.com/user-attachments/assets/1dd17be5-c569-41e5-a1af-986b4218425a" />

### Gameplay Screen
<img width="946" height="535" alt="Gameplay Screen" src="https://github.com/user-attachments/assets/14c43708-742e-40ad-9799-0cfbd0346af7" />

### Result Screen
<img width="905" height="513" alt="Result Screen" src="https://github.com/user-attachments/assets/7d26d4e4-fe20-4e9e-b142-103f11e26fb9" />

---

## 💻 Tech Stack & How to Run
- **Language:** Java
- **GUI Framework:** Java Swing & Java AWT
- **IDE:** Apache NetBeans / VS Code (with Extension Pack for Java)

### Running the Project
1. Open the project folder in **Apache NetBeans** or **VS Code** (with Java Extension Pack).
2. Run the main entry file (`MainFrame.java`).
