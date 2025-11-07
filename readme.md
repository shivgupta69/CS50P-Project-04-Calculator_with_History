Calculator with History

This project is created as part of my CS50P (CS50’s Introduction to Programming with Python) learning journey.
During my CS50P coursework, I built this calculator to practice file handling, functions, loops, and user-input validation.

It is a simple yet powerful command-line calculator that performs basic arithmetic operations and stores each calculation in a history file so users can review or clear previous results.

⸻

Features

• Addition
• Subtraction
• Multiplication
• Division with zero-error handling
• View previous calculations
• Clear calculation history
• Input validation
• Stores all calculations in a text file

⸻

Project Structure

calculator.py – Main Python program
history.txt – Stores calculation history

⸻

How to Run
	1.	Install Python 3.x
	2.	Download project files
	3.	Open the terminal inside the project folder
	4.	Run: python calculator.py

⸻

Usage

When the program starts, it displays:
SIMPLE CALCULATOR (type history, clear or exit)

To calculate, follow:
number operator number

Examples:
8 + 8
10 - 3
6 * 4
20 / 5

Commands:
history → Show saved calculations
clear → Erase history
exit → Exit the program

⸻

History Details

• All calculations are stored in history.txt
• Most recent calculation appears first
• If no data exists → displays: NO HISTORY FOUND!

Example entry:
8 + 4 = 12

⸻

How It Works

calculate()
• Interprets input
• Validates numbers and operator
• Performs operation
• Saves to history

save_to_history()
• Writes each equation and result to history.txt

show_history()
• Prints history in reverse order

clear_history()
• Removes all stored calculations

⸻

Input Rules

Allowed operators: +  -  *  /
Required format: number operator number

Invalid examples:
8++8
8 8 +
eight + two

Division by zero is prevented.

⸻

Example Flow

User: 8 + 2
Output: Result: 10

User: history
Shows previous saved results

User: clear
History cleared

User: exit
Goodbye

⸻

About CS50P

CS50P is Harvard’s Introduction to Programming with Python.
Throughout the course, I learned Python fundamentals such as data types, conditionals, loops, exceptions, functions, and file handling.
During this journey, I built this Calculator with History project to apply these concepts in a practical and interactive way.
