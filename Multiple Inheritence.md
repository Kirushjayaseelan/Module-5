# Arithmetic Operations Using Multiple Inheritance in Python

This Python program demonstrates **multiple inheritance** by performing basic arithmetic operations — Addition, Subtraction, and Division — using three classes.

## 🎯 Aim

To write a Python program to calculate **Add, Sub & Division** using **Multiple Inheritance**.

## 🧠 Algorithm

1. **Define `Calculation1` class**
   - Contains `Summation(a, b)` method to return the sum of two numbers.
2. **Define `Calculation2` class**
   - Contains `Subtraction(a, b)` method to return the difference of two numbers.
3. **Define `Derived` class**
   - Inherits from both `Calculation1` and `Calculation2`.
   - Contains `Division(a, b)` method to return the division result.
4. **Input**
   - Prompt the user to enter two numbers.
5. **Process**
   - Create an object of the `Derived` class.
   - Call `Summation`, `Subtraction`, and `Division` methods.
6. **Output**
   - Display the results of the three operations.

## 💻 Program 
```
class Calculation1:

  def Summation(self, a, b):
    return a + b


class Calculation2:

  def Subtraction(self, a, b):
    return a - b


class Derived(Calculation1, Calculation2):

  def Division(self, a, b):
    if b == 0:
      return "Undefined (division by zero)"
    return a / b


num1 = float(input("Enter first number: "))
num2 = float(input("Enter second number: "))

calc = Derived()

print("\n--- Results ---")
print(f"Addition: {calc.Summation(num1, num2)}")
print(f"Subtraction: {calc.Subtraction(num1, num2)}")
print(f"Division: {calc.Division(num1, num2)}")
```
## Output Example
```
Enter first number: 20
Enter second number: 4

--- Results ---
Addition: 24.0
Subtraction: 16.0
Division: 5.0
```

## Result
A Python program was implemented demonstrating multiple inheritance where Calculation1 provides Summation(a, b), Calculation2 provides Subtraction(a, b), and Derived inherits from both while adding Division(a, b) to compute and display all three arithmetic results from user input.
