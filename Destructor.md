# Destructor in Python

This project demonstrates how to implement a **destructor** in Python using a simple class.

## 🚀 Overview

The program defines a class `Demo` with:

- A **constructor** `__init__` that initializes an instance variable and prints a message.
- A **destructor** `__del__` that prints a message when the object is destroyed.

## 🧠 Algorithm

1. Define a class named `Demo`.
2. Inside the class, define the `__init__` method:
   - Initialize an instance variable `status` with the value `"Alive"`.
   - Print the value of `status`.
3. Define the `__del__` method:
   - Print a message indicating the object is being destroyed.
4. Outside the class:
   - Create an instance of the `Demo` class.
   - Delete the object using the `del` keyword.
## Program

class Demo:
```
  def __init__(self):
    self.status = "Alive"
    print(f"Status: {self.status}")

  def __del__(self):
    print("Object is being destroyed.")


obj = Demo()
del obj
```
## 🧪 Output
```
Status: Alive
Object is being destroyed.
```
## Result

A Python program was implemented with a Demo class that initializes self.status to "Alive" and prints it inside __init__, prints a destruction message inside __del__, and triggers cleanup outside the class by creating an instance and deleting it with del.
