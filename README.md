# 🏦 Bank Management System (Java)

A console-based Bank Management System built in Java, designed around proper Object-Oriented Programming principles rather than a single procedural script. Supports multiple account types, custom exception handling, and file-based data persistence.

This project was built as a deliberate exercise in applying core OOP concepts — encapsulation, inheritance, polymorphism, and abstraction — to a real, working system instead of isolated textbook examples.

## ✨ Features

- Create **Savings Accounts** (with minimum balance rule) or **Current Accounts** (with overdraft limit)
- Deposit, withdraw, and transfer between accounts
- Transaction history tracking per account
- Custom exception handling for invalid amounts, insufficient funds, and missing accounts
- Data persists across runs — accounts are saved to a file on exit and reloaded on startup
- Auto-generated account numbers, with safe continuation across save/load cycles

## 🧠 OOP Concepts Demonstrated

| Concept | Where |
|---|---|
| **Encapsulation** | `Account.balance` is private; only changeable via validated `deposit()`/`withdraw()` |
| **Abstraction** | `Account` is an abstract class — it defines *what* every account must do, not *how* |
| **Inheritance** | `SavingsAccount` and `CurrentAccount` both extend `Account` |
| **Polymorphism** | `Bank` calls `account.withdraw(amount)` without knowing or caring which subclass it's operating on — each subclass enforces its own rule (minimum balance vs. overdraft limit) |
| **Custom Exceptions** | `InvalidAmountException`, `InsufficientFundsException`, `AccountNotFoundException` — real `throw`/`catch` instead of error codes or null checks |
| **File I/O** | Account data is serialized to a plain text file and reconstructed on load |

## 🛠️ Tech Stack

- **Language:** Java (no external libraries/frameworks)
- **Storage:** Plain text file (`accounts.txt`) — no database required

## 📁 Project Structure

```
.
├── Account.java                    # Abstract base class — shared fields, deposit logic, abstract withdraw()
├── SavingsAccount.java             # Account with a minimum balance rule
├── CurrentAccount.java             # Account with an overdraft limit
├── Bank.java                       # Manages all accounts (HashMap), handles create/deposit/withdraw/transfer, file persistence
├── BankApp.java                    # Main class — menu loop only, delegates all logic to Bank
├── InvalidAmountException.java     # Thrown when an amount is zero or negative
├── InsufficientFundsException.java # Thrown when a withdrawal would break account rules
├── AccountNotFoundException.java   # Thrown when an account number doesn't exist
└── accounts.txt                    # Auto-generated on first exit — stores account data between runs
```

## ▶️ How to Run

```bash
javac *.java
java BankApp
```

> Requires Java 8 or later — no modern-syntax features are used, so it should compile on virtually any JDK version.

## 📋 Sample Interaction

```
--- BANK MENU ---
1. Create Account
2. Deposit
3. Withdraw
4. Transfer
5. Check Balance
6. View Transaction History
7. View All Accounts
8. Exit
Enter choice: 1
Account type: 1. Savings  2. Current
Choose type: 1
Name: Ananya
Initial deposit: 1000
Minimum balance: 500
Interest rate (%): 4
Account created successfully: ACC1001
```

```
Enter choice: 3
Account number: ACC1001
Amount: 600
Error: Withdrawal denied: balance can't go below minimum (500.0) for a savings account.
```

## 💾 Data Persistence

On exit, all accounts are written to `accounts.txt` — one line per account, comma-separated, with the account type as the first field:

```
SAVINGS,ACC1001,Ananya,1000.0,500.0,4.0
CURRENT,ACC1002,Riya,2000.0,1000.0
```

On the next run, `Bank.loadFromFile()` reads this file and reconstructs each account as the correct subclass.

## 🔭 Future Improvements

- [ ] Persist full transaction history, not just final balance
- [ ] Replace the text file with a proper database (MySQL/SQLite)
- [ ] Add an `Admin` vs `Customer` login/role system
- [ ] Add interest calculation for Savings Accounts (the field already exists, just unused so far)
- [ ] GUI version using JavaFX or Swing

## 👤 Author

Ananya — 2nd Year B.Tech CSE, ITER, SOA University
