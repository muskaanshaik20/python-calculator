# python-calculator
A simple calculator built using Python

print("Welcome to My Python Calculator!")

num1 = float(input("Enter first number: "))
operator = input("Enter operator (+, -, *, /): ")
num2 = float(input("Enter second number: "))

if operator == "+":
    print("Result:", num1 + num2)
elif operator == "-":
    print("Result:", num1 - num2)
elif operator == "*":
    print("Result:", num1 * num2)
elif operator == "/":
    if num2 != 0:
        print("Result:", num1 / num2)
    else:
        print("Cannot divide by zero") 
        
# Python Calculator 🧮

A simple calculator application developed using Python.

## Features
- Addition
- Subtraction
- Multiplication
- Division
- Division by zero handling

## Technologies Used
- Python

## How to Run

1. Install Python.
2. Download calculator.py.
3. Open your terminal.
4. Run:

```bash
python calculator.py
```

## Author
Muskaan Shaik

else:
    print("Invalid operator")
