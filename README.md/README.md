# Student Information System

A simple beginner-level Python mini project that collects student details and displays them in a neat format.

## About the Project

This project was created while learning Python basics.  
It takes student information from the user and shows it on the screen with a few simple calculations.

## Features

- Takes student details as input.
- Displays the entered details neatly.
- Calculates the birth year.
- Checks whether the student is an adult.

## Topics Used

- Variables
- Input and Output
- Data Types
- Type Casting
- Arithmetic Operators
- Comparison Operators
- Basic Assignment (`=`)

## How It Works

1. The program asks the user to enter student details.
2. It stores the values in variables.
3. It prints the details on the screen.
4. It calculates the birth year, years left to become 25, and adult status.

## Sample Output

```text
Enter your Name: Sriharshini
Enter your age: 20
Enter your college name: Vaageswari college of Engineering
Enter your branch name: CSE(AI&ML)
Enter your cgpa: 7.20
Enter your dream job: AI Engineer

Name: Sriharshini
Age: 20
College: Vaageswari college of Engineering
Branch: CSE(AI&ML)
CGPA: 7.19
Dream Job: AI Engineer
Birth year: 2006
Years Left: 5
Adult: True
```

## Code Preview

```python
student_name = input("Enter your Name: ")
student_age = int(input("Enter your age: "))
student_college = input("Enter your college name: ")
student_branch = input("Enter your branch name: ")
student_cgpa = float(input("Enter your cgpa: "))
student_dream_job = input("Enter your dream job: ")

current_year = 2026
birth_year = current_year - student_age
years_left_to_become_25 = 25 - student_age
is_adult = student_age >= 18
```

## Author

Sriharshini Nalla  
B.Tech Final Year Student  
Aspiring AI Engineer