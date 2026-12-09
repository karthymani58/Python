# Python Assignment 3: While Loop, For Loop and Functions

## Description
This assignment has three small Python programs that practise loops, control statements and functions.

| # | Program | Concept used |
|---|---------|--------------|
| 1 | Number Guessing Game | `while` loop, `continue`, `break`, `else` |
| 2 | Multiplication Table Generator | `for` loop, `range()` |
| 3 | BMI Calculator | Function with `return` |

## Requirements
- Python 3.x
- No external libraries needed

## How to Run
```
python guessing_game.py
python multiplication_table.py
python bmi_calculator.py
```

## 1. Number Guessing Game (`guessing_game.py`)

The player has 3 attempts to guess a secret number between 1 and 10.

**How it works**
- `secret_number` is set in the code. (To use a random number instead, add `import random` and use `secret_number = random.randint(1, 10)`.)
- `continue`: if the guess is outside 1 to 10, a message is shown and the loop restarts. The attempt is not used.
- `break`: ends the loop when the guess is correct.
- `else`: runs only if the loop finishes without `break`, and prints "Better luck next time!".

**Sample output**
```
Guess the number (between 1 and 10): 2
Too low. Try again.
Guess the number (between 1 and 10): 15
Your guess is out of range. Please guess a number between 1 and 10.
Guess the number (between 1 and 10): 5
Too high. Try again.
Guess the number (between 1 and 10): 3
Congratulations! You guessed the correct number.
```

## 2. Multiplication Table Generator (`multiplication_table.py`)

Takes a number from the user and prints its table from 1 to 10.

**How it works**
- `range(1, 11)` gives the numbers 1 to 10.
- Each loop multiplies the user's number by `i` and prints the result.

**Sample output**
```
Enter the number for which you want the multiplication table: 5
5 x 1 = 5
5 x 2 = 10
...
5 x 10 = 50
```

## 3. BMI Calculator (`bmi_calculator.py`)

Calculates Body Mass Index using: `BMI = weight (kg) / height (m)²`

**How it works**
- `calculate_bmi(weight, height)` returns the BMI.
- The result is shown with 2 decimal places.

**Sample output**
```
Enter your weight in kg: 58
Enter your height in meters: 1.62
Your BMI is: 22.10
```
## LINK : https://colab.research.google.com/drive/1PvnzNJOuQhD33xMEfuaNUJL1Yr44lyAJ#scrollTo=Ia_YWzC0bTLM
## Author
Karthik.M
