# Hierarchical Inheritance in Python

This Python project demonstrates **Hierarchical Inheritance** using a base class `Details` and two derived classes `Employee` and `Patient`. The program collects and displays details for both employees and patients.

## 🎯 Aim

To write a Python program that uses **Hierarchical Inheritance** to input and display **Employee** and **Patient** details.

## 📘 Description

- **Base Class:** `Details`
  - Stores common attributes: `name`, `age`
  - Provides methods: `getName()`, `getAge()`

- **Derived Class 1:** `Employee`
  - Inherits from `Details`
  - Adds: `employee_id`, `department`
  - Method: `getEmployeeDetails()`

- **Derived Class 2:** `Patient`
  - Inherits from `Details`
  - Adds: `patient_id`, `disease`
  - Method: `getPatientDetails()`

## 🧠 Algorithm

1. Create base class `Details` with common attributes.
2. Create `Employee` class extending `Details`, adding employee-specific data.
3. Create `Patient` class extending `Details`, adding patient-specific data.
4. Get user input for employee and patient data.
5. Display collected information using class methods.

## Program
```
class Details:

  def __init__(self):
    self.name = ""
    self.age = 0

  def getName(self):
    self.name = input("Enter name: ")

  def getAge(self):
    self.age = int(input("Enter age: "))


class Employee(Details):

  def __init__(self):
    super().__init__()
    self.employee_id = ""
    self.department = ""

  def getEmployeeDetails(self):
    self.getName()
    self.getAge()
    self.employee_id = input("Enter employee ID: ")
    self.department = input("Enter department: ")

  def displayEmployeeDetails(self):
    print("\n--- Employee Details ---")
    print(f"Name: {self.name}")
    print(f"Age: {self.age}")
    print(f"Employee ID: {self.employee_id}")
    print(f"Department: {self.department}")


class Patient(Details):

  def __init__(self):
    super().__init__()
    self.patient_id = ""
    self.disease = ""

  def getPatientDetails(self):
    self.getName()
    self.getAge()
    self.patient_id = input("Enter patient ID: ")
    self.disease = input("Enter disease: ")

  def displayPatientDetails(self):
    print("\n--- Patient Details ---")
    print(f"Name: {self.name}")
    print(f"Age: {self.age}")
    print(f"Patient ID: {self.patient_id}")
    print(f"Disease: {self.disease}")


emp = Employee()
emp.getEmployeeDetails()

pat = Patient()
pat.getPatientDetails()

emp.displayEmployeeDetails()
pat.displayPatientDetails()
```
## Sample Output
```
Enter name: Kavya
Enter age: 28
Enter employee ID: EMP102
Enter department: Engineering
Enter name: Rohan
Enter age: 34
Enter patient ID: PAT409
Enter disease: Seasonal Flu

--- Employee Details ---
Name: Kavya
Age: 28
Employee ID: EMP102
Department: Engineering

--- Patient Details ---
Name: Rohan
Age: 34
Patient ID: PAT409
Disease: Seasonal Flu
```
## Result
A Python program was implemented demonstrating hierarchical inheritance with Details as the base class providing name, age, getName(), and getAge(), and Employee and Patient as derived classes adding and displaying their respective role-specific details.

