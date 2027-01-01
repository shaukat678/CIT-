
---
title: "Week 13 — AI-Assisted Coding"
description: "Learn programming fundamentals and use AI tools to write, understand, debug, and improve code."
---

# Week 13 — AI-Assisted Coding

## 1. Learning Objectives

By the end of this week, students will be able to:

- Explain what programming is and how AI supports coding.
- Understand variables, data types, operators, and conditional statements.
- Identify the basic structure of a Python program.
- Use AI to generate simple code.
- Read and explain AI-generated code.
- Identify and fix common programming errors.
- Write effective prompts for coding assistants.
- Test code and verify AI-generated solutions.
- Understand responsible and ethical AI-assisted programming.

## 2. What Is Programming?

Programming is the process of giving instructions to a computer to perform a task.

A programming language allows humans to communicate instructions to computers.

Examples include:

| Language | Common Uses |
|---|---|
| Python | Automation, AI, data science |
| JavaScript | Websites and web applications |
| Java | Software and Android applications |
| C++ | Games and system software |
| PHP | Server-side web development |

### What Is AI-Assisted Coding?

AI-assisted coding means using artificial intelligence tools to help with programming tasks.

AI coding assistants can:

- Generate code from written instructions.
- Explain programming concepts.
- Find possible errors.
- Suggest improvements.
- Convert code from one language to another.
- Generate examples and practice exercises.

**Important:** AI-generated code should always be reviewed and tested. AI can make mistakes.

## 3. Introduction to Python

Python is a beginner-friendly programming language with simple and readable syntax.

### Your First Python Program

```python
print("Hello, World!")
```

**Output:**

```text
Hello, World!
```

The `print()` function displays information on the screen.

### Variables

Variables store information that a program can use.

```python
student_name = "Ali"
student_age = 18
course = "Programming Foundations"

print(student_name)
print(student_age)
print(course)
```

### Common Data Types

| Data Type | Description | Example |
|---|---|---|
| String | Text | `"Hello"` |
| Integer | Whole number | `25` |
| Float | Decimal number | `3.14` |
| Boolean | True or False | `True` |

Example:

```python
name = "Ahmed"
age = 20
marks = 85.5
is_student = True

print(name)
print(age)
print(marks)
print(is_student)
```

## 4. Operators in Python

Operators perform calculations and comparisons.

### Arithmetic Operators

| Operator | Purpose | Example |
|---|---|---|
| `+` | Addition | `5 + 3` |
| `-` | Subtraction | `5 - 3` |
| `*` | Multiplication | `5 * 3` |
| `/` | Division | `6 / 3` |
| `%` | Remainder | `7 % 2` |
| `**` | Power | `2 ** 3` |

Example:

```python
a = 10
b = 5

print(a + b)
print(a - b)
print(a * b)
print(a / b)
```

## 5. Conditional Statements

Conditional statements allow a program to make decisions.

### Example: Check Marks

```python
marks = 75

if marks >= 50:
    print("Pass")
else:
    print("Fail")
```

**Output:**

```text
Pass
```

### Multiple Conditions

```python
marks = 85

if marks >= 80:
    print("Grade A")
elif marks >= 70:
    print("Grade B")
elif marks >= 60:
    print("Grade C")
else:
    print("Needs Improvement")
```

## 6. Loops

Loops repeat instructions.

### For Loop

```python
for number in range(1, 6):
    print(number)
```

Output:

```text
1
2
3
4
5
```

### While Loop

```python
counter = 1

while counter <= 5:
    print(counter)
    counter += 1
```

## 7. Functions

A function is a reusable block of code that performs a specific task.

```python
def greet_user(name):
    print("Welcome", name)

greet_user("Ali")
greet_user("Sara")
```

Output:

```text
Welcome Ali
Welcome Sara
```

### Function with a Return Value

```python
def add_numbers(a, b):
    return a + b

result = add_numbers(10, 20)

print(result)
```

Output:

```text
30
```

## 8. Using AI for Coding

AI coding assistants can help students understand programming and develop solutions.

Examples of AI tools include:

- ChatGPT
- GitHub Copilot
- Gemini
- Claude

### Common Coding Tasks for AI

1. Generate a basic Python program.
2. Explain an unfamiliar line of code.
3. Find errors in a program.
4. Suggest a simpler solution.
5. Create practice exercises.
6. Explain the output of a program.

### Example AI Prompt

```text
Act as a beginner-friendly Python tutor.

Write a Python program that asks the user
for two numbers and displays their sum.

Requirements:
1. Use input().
2. Convert inputs into numbers.
3. Use a variable to store the result.
4. Explain every line in simple language.
```

### Understanding AI-Generated Code

Example:

```python
number1 = int(input("Enter first number: "))
number2 = int(input("Enter second number: "))

total = number1 + number2

print("Total:", total)
```

Explanation:

- `input()` receives information from the user.
- `int()` converts the input into a whole number.
- `total` stores the addition result.
- `print()` displays the result.

## 9. AI-Assisted Debugging

Debugging means identifying and fixing errors in a program.

### Common Programming Errors

| Error | Meaning |
|---|---|
| Syntax Error | Code violates language rules |
| Name Error | A variable or function name is undefined |
| Type Error | An operation uses incompatible data types |
| Indentation Error | Python code has incorrect indentation |
| Logic Error | Program runs but produces an incorrect result |

### Example: Find the Error

Incorrect code:

```python
age = input("Enter your age: ")

if age >= 18:
    print("Adult")
else:
    print("Minor")
```

The problem is that `input()` returns text, while the comparison expects a number.

Corrected code:

```python
age = int(input("Enter your age: "))

if age >= 18:
    print("Adult")
else:
    print("Minor")
```

### AI Debugging Prompt

```text
Act as a Python debugging tutor.

Review the following code.

1. Identify the error.
2. Explain why it happens.
3. Provide corrected code.
4. Explain the correction.
5. Suggest one test case.

Do not change the program's original purpose.

[Paste code here]
```

## 10. Effective Prompt Engineering for Coding

A good coding prompt should explain the task, language, requirements, and expected output.

### Weak Prompt

```text
Make a calculator.
```

### Improved Prompt

```text
Create a simple calculator in Python.

Requirements:
- Ask the user for two numbers.
- Support addition, subtraction,
  multiplication, and division.
- Ask the user to select an operation.
- Handle division by zero.
- Display a clear result.
- Explain the code for a beginner.
```

### Coding Prompt Formula

**Role + Task + Language + Requirements + Output + Explanation**

## 11. Practical Project: Student Marks Calculator

Students will build a simple marks calculator with AI assistance.

### Project Requirements

- Ask for a student's name.
- Ask for marks in three subjects.
- Calculate total marks.
- Calculate average marks.
- Display the student's result.
- Assign a grade using conditional statements.

### Starter Code

```python
student_name = input("Enter student name: ")

subject1 = float(input("Enter marks for subject 1: "))
subject2 = float(input("Enter marks for subject 2: "))
subject3 = float(input("Enter marks for subject 3: "))

total = subject1 + subject2 + subject3
average = total / 3

print("Student:", student_name)
print("Total Marks:", total)
print("Average:", average)

if average >= 80:
    print("Grade: A")
elif average >= 70:
    print("Grade: B")
elif average >= 60:
    print("Grade: C")
else:
    print("Grade: Needs Improvement")
```

### Student Tasks

1. Run the program.
2. Enter different test values.
3. Ask AI to explain the code.
4. Ask AI to suggest one improvement.
5. Add input validation.
6. Explain the final program to the instructor.

## 12. Responsible AI Coding

Students must understand that AI is an assistant, not a replacement for learning.

### Best Practices

- Understand code before submitting it.
- Test AI-generated programs.
- Never share passwords or private information in prompts.
- Do not submit copied code as entirely original work.
- Verify AI explanations and suggestions.
- Follow course and project requirements.
- Give credit when required by the instructor.

## 13. Classroom Activities

### Activity 1: First Python Program

Write a program that displays:

```text
My name is [Your Name]
I am learning Python.
I want to become a programmer.
```

### Activity 2: AI Code Explanation

Ask an AI assistant to explain a Python program containing variables, conditions, and loops.

Students should explain the code in their own words.

### Activity 3: Debugging Challenge

The instructor provides a program containing a syntax, type, or logic error.

Students identify the issue, correct it, and test the solution.

### Activity 4: Improve a Program

Ask AI to suggest improvements to the Student Marks Calculator.

Students must review and test the suggested changes.

## 14. Four-Hour Class Schedule

| Time | Topic |
|---|---|
| 30 minutes | Programming and AI coding introduction |
| 45 minutes | Python fundamentals |
| 30 minutes | Conditions, loops, and functions |
| 30 minutes | AI-assisted code generation |
| 30 minutes | Debugging and error handling |
| 45 minutes | Practical project |
| 30 minutes | Review, quiz, and discussion |

## 15. Knowledge Assessment

### Multiple Choice Questions

**Q1. What is programming?**

A. Designing images  
B. Giving instructions to a computer  
C. Browsing the internet  
D. Editing videos  

**Q2. Which language is commonly used for AI and data science?**

A. Python  
B. HTML  
C. CSS  
D. XML  

**Q3. Which Python function displays output?**

A. input()  
B. print()  
C. scan()  
D. show()  

**Q4. Which data type stores True or False?**

A. String  
B. Float  
C. Boolean  
D. Integer  

**Q5. What is debugging?**

A. Creating a presentation  
B. Finding and fixing code errors  
C. Installing a browser  
D. Formatting a document  

**Q6. What does a loop do?**

A. Repeats instructions  
B. Deletes variables  
C. Closes a program  
D. Changes a computer  

**Q7. What does `int()` do?**

A. Displays text  
B. Converts a value to an integer  
C. Creates a loop  
D. Defines a function  

**Q8. Can AI-generated code contain errors?**

A. No  
B. Yes  
C. Only in Python  
D. Only in large projects  

### Answer Key

| Question | Answer |
|---|---|
| 1 | B |
| 2 | A |
| 3 | B |
| 4 | C |
| 5 | B |
| 6 | A |
| 7 | B |
| 8 | B |

## 16. Homework Assignment

**Task: Create a Simple Personal Information Program**

Write a Python program that:

1. Asks for the user's name.
2. Asks for their age.
3. Asks for their favorite subject.
4. Displays all entered information.
5. Uses at least three variables.
6. Includes a conditional statement.

### AI Requirement

Use an AI assistant to:

- Explain your program.
- Suggest one improvement.
- Identify one possible error.
- Help you understand the correction.

Submit the original code, improved code, and a short explanation of what you learned.

## 17. Project Evaluation Rubric

| Criteria | Marks |
|---|---:|
| Correct use of variables | 10 |
| Correct input and output | 10 |
| Conditional statements | 15 |
| Program functionality | 20 |
| AI-assisted explanation | 15 |
| Testing and debugging | 20 |
| Presentation and understanding | 10 |
| **Total** | **100** |

## 18. Frequently Asked Questions

**Q1. Do I need previous programming experience?**

No. This week starts with basic Python concepts.

**Q2. Can AI write an entire program?**

AI can generate programs, but students must understand, review, and test the code.

**Q3. Is Python difficult to learn?**

Python is considered beginner-friendly because its syntax is relatively readable.

**Q4. What should I do if AI gives incorrect code?**

Check the error, test the program, and ask AI to explain the problem. Verify the correction yourself.

**Q5. Is AI-assisted coding the same as learning programming?**

No. AI can support learning, but understanding programming concepts and developing problem-solving skills remain essential.

## 19. Student Completion Checklist

- [ ] I understand what programming is.
- [ ] I can write a basic Python program.
- [ ] I understand variables and data types.
- [ ] I can use arithmetic operators.
- [ ] I can write conditional statements.
- [ ] I understand loops and functions.
- [ ] I can ask AI to generate simple code.
- [ ] I can explain AI-generated code.
- [ ] I can identify common programming errors.
- [ ] I can test and improve a program.
- [ ] I completed the Student Marks Calculator.

## 20. References and Learning Resources

- Python Official Documentation: https://docs.python.org/3/
- Python Beginner Tutorial: https://www.python.org/about/gettingstarted/
- W3Schools Python Tutorial: https://www.w3schools.com/python/
- Google Colab: https://colab.research.google.com/
- GitHub: https://github.com/
- ChatGPT: https://chatgpt.com/

## 21. Next Week Preview

**Week 14 — Final Project Development and Presentation**

Students will combine their skills from previous weeks to plan, develop, test, and present a practical project using AI tools and digital productivity applications.
