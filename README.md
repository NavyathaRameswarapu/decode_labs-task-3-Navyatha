# 🔐 Password Generator Project

A simple and secure **Python Password Generator** that creates strong random passwords using letters, numbers, and special characters. This project was developed as part of my **Decode Labs Internship**.

---

## 🚀 Project Overview

This application generates a random password based on user-defined length. It uses Python's built-in libraries to ensure randomness and security.

---

## ✨ Features

✅ Generates strong random passwords
✅ Includes uppercase & lowercase letters
✅ Includes digits (0-9)
✅ Includes special characters
✅ User-defined password length
✅ Simple and beginner-friendly CLI project

---

## 🛠️ Technologies Used

* Python 3.x
* Random module
* String module
* Command Line Interface (CLI)

---

## 📂 Project Structure

```text
decode_labs-task-3-Navyatha/
│
├── password_generator.py
└── README.md
```

---

## ▶️ How to Run the Project

### Requirements

* Python 3 installed on your system

### Steps

1. Download or clone the repository
2. Open terminal in project folder
3. Run the program using:

```bash
python password_generator.py
```

4. Enter password length
5. Get your secure password instantly

---

## 📸 Sample Output

```text
Enter password length: 12

Generated Secure Password:
A9#kLm@2Pq!8
```

---

## 💡 Code Explanation

### Generate Password Function

```python
def generate_password(length):
```

Creates a password using random characters.

### Character Set

```python
string.ascii_letters + string.digits + string.punctuation
```

Includes all possible characters for strong password generation.

### Random Selection

```python
random.choice(characters)
```

Selects characters randomly to build password.

---

## 🎯 Learning Outcomes

Through this project, I learned:

* Python functions
* Random module usage
* String manipulation
* Looping concepts
* User input handling
* Building CLI applications

---

## 🔗 Repository Link

https://github.com/NavyathaRameswarapu/decode_labs-task-3-Navyatha

---

## 👨‍💻 Author

**Navyatha Rameswarapu**
Python Programming Intern
Decode Labs

🔗 GitHub Profile: https://github.com/NavyathaRameswarapu

---

## 📜 License

This project is developed for educational purposes as part of the Decode Labs Internship Program.

---

### ⭐ If you like this project, please consider starring the repository!
