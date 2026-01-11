# 🚗 Car Rental System (Python GUI)

A robust desktop application designed to streamline vehicle rental operations. Built with **Python** and a **Graphical User Interface (GUI)**, this system replaces manual logging with an interactive dashboard for managing cars, customers, and billing.

## 📖 Project Overview
Unlike simple command-line tools, this project features a user-friendly windowed interface. Staff can view available cars in real-time, click to select vehicles for rent, and automatically calculate costs based on the duration of use.

**Developed by:** Group 4 (CCIT-FTUI)
* **Gafrilatif Aviandi Putra Adnanta**
* **Muhamad Farhan Budiana**
* **Muhammad Zidan Satrio**

## 🛠️ Tech Stack
* **Language:** Python 3
* **GUI Framework:** Tkinter (Python's standard GUI library) [or replace with PyQt if you used that]
* **Data Storage:** `.txt` / `.csv` files (File handling for data persistence)
* **Architecture:** Event-driven programming

## ✨ Key Features
* **🖥️ Interactive Dashboard:** A visual menu with buttons to navigate between "Rent Car", "Return Car", and "View Inventory".
* **📋 Stock Monitoring:** Displays the list of cars and their availability status in a structured table or list view.
* **🧾 Automated Billing:**
    * Input customer details and rental duration via text fields.
    * The system computes the total price automatically based on hourly/daily rates.
    * Displays a generated invoice on the screen.
* **💾 Data Persistence:** Updates the inventory file instantly when a car is rented or returned, ensuring data is saved even after closing the app.

## ⚙️ How It Works
1.  **Launch:** Opening the app presents the Main Menu window.
2.  **Rent a Vehicle:**
    * User selects a car from the available list.
    * Fills in the "Customer Name" and "Rental Period" fields.
    * Clicks "Book". The system reduces stock and logs the rental time.
3.  **Return a Vehicle:**
    * User enters the rental ID or car details.
    * The system calculates the elapsed time and generates the final bill (Total Cost = Rate x Time).
    * Stock is replenished in the database.

## 🚀 How to Run
1.  **Prerequisites:** Ensure **Python 3.x** is installed on your machine.
2.  **Clone the Repo:**
    ```bash
    git clone [https://github.com/YourUsername/Car-Rental-System-GUI.git](https://github.com/YourUsername/Car-Rental-System-GUI.git)
    ```
3.  **Run the Application:**
    * Open your terminal/command prompt.
    * Navigate to the folder.
    * Run the main Python file:
    ```bash
    python main.py
    ```
    *(A window should pop up immediately).*

## 📄 License
This project was submitted as a Final Python Project for the **CCIT-FTUI** program.