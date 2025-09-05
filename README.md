💰 Personal Expense Tracker
INDUSTRY
Data Science, Python Application Development
DATE
September 2024
SERVICES
Expense Tracking • Budget Management • File Handling
📌 Project Overview
In today’s fast-paced world, individuals need to track and manage their expenses effectively. This project implements a menu-driven personal expense tracker that allows users to:
Log daily expenses
Categorize spending
Set and monitor monthly budgets
Save and load expense data from a CSV file
The goal is to provide users with a practical tool for financial awareness and control.
🎯 Objectives
Design and implement a personal expense tracker in Python.
Enable users to categorize expenses and set monthly budgets.
Implement file-handling functionality to save/load expense data.
Provide an interactive, user-friendly menu-driven interface.
🛠 Features & Steps
1. Add an Expense
Input: Date (YYYY-MM-DD), Category, Amount, Description
Stored as a dictionary in a list:
{'date': '2024-09-18', 'category': 'Food', 'amount': 15.50, 'description': 'Lunch with friends'}
2. View Expenses
Displays all stored expenses with validation.
Skips incomplete entries and notifies the user.
3. Set & Track Budget
User sets a monthly budget.
Calculates total expenses so far.
Provides feedback:
Exceeded Budget → warning
Within Budget → shows remaining balance
4. Save & Load Expenses
Save expenses to a CSV file (date, category, amount, description).
Load expenses at startup to continue from the last session.
5. Interactive Menu
Options:
Add Expense
View Expenses
Track Budget
Save Expenses
Exit
Calls the respective functions based on user input.
🚀 Key Achievements
✅ Built a complete expense management workflow in Python
✅ Implemented budget tracking with warnings & remaining balance
✅ Added CSV file-handling for persistence across sessions
✅ Designed a menu-driven interface for ease of use
✅ Delivered a practical personal finance application
🛠 Tools & Libraries Used
Python
CSV Module (file handling)
Datetime (date handling & validation)
