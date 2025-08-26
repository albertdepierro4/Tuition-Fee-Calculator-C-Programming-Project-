# Tuition-Fee-Calculator-C-Programming-Project-
C program that calculates tuition fees across three academic terms based on units taken, including a registration fee, per-unit fee, and additional excess-unit charges


## 📌 Overview

This program, written in **C**, calculates the total tuition fee for three academic terms. The calculation includes:

* A flat **registration fee**.
* A **per-unit fee**.
* An **excess fee** applied for every block of 12 units above the first unit.

The project demonstrates structured programming in C, including **function decomposition**, **constants with `#define`**, and **user input handling**.

---

## 🛠️ Features

* User inputs the number of units for **three academic terms**.
* Calculates the tuition for each term individually, then sums them.
* Uses separate functions:

  * `termFee(units)` → Calculates fees for one term.
  * `calculateFee(first, second, third)` → Aggregates across all terms.
* Employs constants for fee values (`REG_FEE`, `UNIT_FEE`, `EXCESS_FEE`) to make the program easy to modify.


👉 This one is great to showcase as a **C fundamentals project** — especially because it uses multiple functions and constants, making it more structured than your cosine program.

Do you want me to also **write the GitHub project description (short blurb)** like the one-liner you’d put at the top of the repo page?
