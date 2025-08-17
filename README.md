Banking System Mini Project
Overview
This project is a simple Banking System developed in Java as a console application. It allows users to create a bank account, view the balance, deposit money, withdraw money, and exit the application. The project demonstrates key concepts of Object-Oriented Programming (OOP), console input handling, and basic banking operations.

Features
Create a bank account with account holder’s name and account number.

View account details and current balance.

Deposit money into the account.

Withdraw money from the account (with balance check).

Exit the application gracefully.

Technologies Used
Java SE (Standard Edition)

Java Console Input/Output

Object-Oriented Programming principles

Project Structure
Account class: Represents a bank account, stores account details, and defines methods for deposit, withdrawal, and display.

BankingSystem class: Contains the main method and user interface logic to interact with the user through the console.

How to Run
Save the source code into a file named BankingSystem.java.

Open a terminal or command prompt and navigate to the directory containing the file.

Compile the program using:

bash
javac BankingSystem.java
Run the compiled program using:

bash
java BankingSystem
Follow the on-screen menu to use the banking system features.

Sample Usage
text
--- BANKING SYSTEM ---
1. Create Account
2. View Balance
3. Deposit
4. Withdraw
5. Exit
Choose operation: 1
Enter Customer Name: John Doe
Enter Account Number: 12345
Account Successfully Created!
Name: John Doe
Account Number: 12345
Balance: 0.0

Choose operation: 3
Enter deposit amount: 5000
Deposited: 5000.0

Choose operation: 2
Name: John Doe
Account Number: 12345
Balance: 5000.0

Choose operation: 4
Enter withdraw amount: 1000
Withdrawn: 1000.0

Choose operation: 2
Name: John Doe
Account Number: 12345
Balance: 4000.0

Choose operation: 5
Thank you for using the Banking System!
Potential Enhancements
Add persistent storage to save account data between runs (file or database).

Add user authentication for security.

Implement a graphical user interface (GUI) for better usability.

Support multiple accounts with account management functionality.
