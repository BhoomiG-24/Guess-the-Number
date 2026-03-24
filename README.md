# 🎯 Guess the Number Game (Python)

A simple and fun command-line game built using Python where the user tries to guess a randomly generated number.

---

## 📌 Description

This is a beginner-friendly Python project that generates a random number between **1 and 100**, and the user has to guess it correctly.

The program provides hints like:

* 📉 "Too small" → if your guess is lower
* 📈 "Too big" → if your guess is higher
* 🎉 "Correct Guess" → when you win

You can also quit anytime by entering **Q**.

---

## 🚀 Features

* Random number generation 🎲
* Infinite guessing loop until correct guess
* User-friendly hints
* Input validation (handles invalid inputs)
* Option to quit anytime

---

## 🛠️ Technologies Used

* Python 🐍
* `random` module

---

## 📂 Project Structure

```
guess-the-number/
│── guess_game.py
│── README.md
```

---

## ▶️ How to Run

1. Make sure Python is installed on your system
2. Clone the repository:

   ```bash
   git clone https://github.com/your-username/guess-the-number.git
   ```
3. Navigate to the folder:

   ```bash
   cd guess-the-number
   ```
4. Run the program:

   ```bash
   python guess_game.py
   ```

---

## 💻 Code

```python
# Guess the number game
import random

target = random.randint(1, 100)

while True:
    userchoice = input("Guess the target or Quit(Q): ")

    if userchoice.upper() == "Q":
        break

    if not userchoice.isdigit():
        print("Please enter a valid number!")
        continue

    userchoice = int(userchoice)

    if userchoice == target:
        print("Success: Correct Guess!! 🎉")
        break
    elif userchoice < target:
        print("Too small. Try a bigger number.")
    else:
        print("Too big. Try a smaller number.")

print("---- GAME OVER ----")
```

---

## 🎯 Learning Outcomes

* Understanding loops (`while True`)
* Using conditional statements (`if-elif-else`)
* Working with user input
* Using Python's `random` module
* Basic input validation

---

## 📌 Future Improvements

* Add difficulty levels (Easy/Medium/Hard)
* Limit number of attempts
* Add score tracking 🏆
* Create a GUI version using Tkinter

---


