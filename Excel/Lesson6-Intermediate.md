# Microsoft Excel – Intermediate Level
## Lesson 01: Introduction to Intermediate Excel and Formula Fundamentals

### 1. Introduction

Microsoft Excel is a spreadsheet application used to organize, calculate, analyze, and present data.

At the beginner level, students learned how to create workbooks, enter information, format cells, and work with worksheets.

At the intermediate level, students will learn how to use formulas and functions to perform calculations automatically and work more efficiently with larger datasets.

### 2. Learning Objectives

By the end of this lesson, students will be able to:

1. Understand the difference between formulas and functions.
2. Create basic Excel formulas.
3. Identify Excel operators.
4. Use cell references in calculations.
5. Apply mathematical formulas to practical data.
6. Understand common formula errors.
7. Use AutoSum to calculate totals.

### 3. What Is an Excel Formula?

A formula is an expression used to perform calculations in Excel.

Every Excel formula begins with an equal sign (`=`).

**Examples:**

```excel
=10+20
=50-15
=8*5
=100/4
```

Excel calculates the result automatically.

### 4. What Is an Excel Function?

A function is a predefined formula in Excel that performs a particular calculation.

Instead of writing a long calculation manually, students can use built-in functions.

**Examples:**

```excel
=SUM(A1:A5)
=AVERAGE(B1:B5)
=MAX(C1:C10)
=MIN(C1:C10)
=COUNT(A1:A10)
```

### 5. Difference Between Formula and Function

| Formula | Function |
|---|---|
| Created by the user. | Predefined by Excel. |
| Can use operators and cell references. | Uses a predefined function name and arguments. |
| Example: `=A1+B1` | Example: `=SUM(A1:B1)` |

### 6. Excel Mathematical Operators

Excel uses different operators to perform mathematical calculations.

| Operator | Meaning | Example | Result |
|---|---|---|---|
| `+` | Addition | `=10+5` | 15 |
| `-` | Subtraction | `=10-5` | 5 |
| `*` | Multiplication | `=10*5` | 50 |
| `/` | Division | `=10/5` | 2 |
| `^` | Power | `=2^3` | 8 |
| `%` | Percentage | `=50%` | 0.5 |

### 7. Order of Operations in Excel

Excel follows mathematical order of operations.

The general order is:

1. Parentheses
2. Exponents
3. Multiplication and Division
4. Addition and Subtraction

**Example 1:**

```excel
=10+5*2
```

Result: 20

**Example 2:**

```excel
=(10+5)*2
```

Result: 30

**Important:** Parentheses can change the result of a calculation.

### 8. Using Cell References in Formulas

A cell reference identifies the location of a cell in a worksheet.

For example:

- A1 means column A, row 1.
- B2 means column B, row 2.
- C5 means column C, row 5.

Instead of entering numbers directly, students can use cell references.

**Example:**

| Cell | Value |
|---|---:|
| A1 | 100 |
| B1 | 50 |
| C1 | `=A1+B1` |

Result in C1: **150**

If the value in A1 changes, Excel automatically updates the result in C1.

### 9. Practical Example: Student Marks Calculation

Create the following table in Excel:

| Roll No. | Student Name | English | Maths | Science | Total |
|---|---|---:|---:|---:|---:|
| 1 | Ali | 75 | 80 | 85 | |
| 2 | Sara | 90 | 88 | 92 | |
| 3 | Ahmed | 65 | 70 | 75 | |
| 4 | Ayesha | 80 | 85 | 90 | |

**Steps to calculate total marks:**

1. Select cell F2.
2. Type the following formula:

```excel
=C2+D2+E2
```

3. Press Enter.
4. The total marks will appear.
5. Copy the formula down to the remaining students.

Alternatively, use:

```excel
=SUM(C2:E2)
```

### 10. Introduction to Important Excel Functions

#### A. SUM Function

The SUM function adds numbers.

**Syntax:**

```excel
=SUM(number1, number2, ...)
```

**Example:**

```excel
=SUM(A1:A5)
```

This adds all numerical values from A1 to A5.

#### B. AVERAGE Function

The AVERAGE function calculates the arithmetic mean.

**Example:**

```excel
=AVERAGE(B2:B6)
```

#### C. MAX Function

The MAX function identifies the largest numerical value.

**Example:**

```excel
=MAX(C2:C10)
```

#### D. MIN Function

The MIN function identifies the smallest numerical value.

**Example:**

```excel
=MIN(C2:C10)
```

#### E. COUNT Function

The COUNT function counts cells containing numbers.

**Example:**

```excel
=COUNT(A1:A10)
```

### 11. Using AutoSum

AutoSum is a built-in Excel feature that quickly inserts a SUM formula.

**Steps:**

1. Enter numerical values in a column.
2. Select the empty cell below the numbers.
3. Open the Home tab.
4. Click AutoSum (Σ).
5. Check the suggested cell range.
6. Press Enter.

**Shortcut:**

```text
Alt + =
```

### 12. Common Excel Formula Errors

| Error | Meaning |
|---|---|
| `#DIV/0!` | A number is being divided by zero or an empty cell. |
| `#VALUE!` | An incorrect value or data type is used in a calculation. |
| `#NAME?` | Excel does not recognize a function name or named reference. |
| `#REF!` | A formula contains an invalid cell reference. |
| `#N/A` | A required value is not available. |

**Important:** Students should check formula spelling, cell references, and data types when errors appear.

### 13. Classroom Practical Activity

**Activity: Create a Student Result Sheet**

Students should create the following worksheet:

| Roll No. | Name | English | Maths | Computer | Total |
|---|---|---:|---:|---:|---:|
| 1 | Ali | 70 | 80 | 90 | |
| 2 | Sara | 85 | 90 | 95 | |
| 3 | Ahmed | 60 | 75 | 80 | |
| 4 | Ayesha | 90 | 85 | 88 | |
| 5 | Hamza | 75 | 70 | 85 | |

**Tasks:**

1. Calculate total marks using SUM.
2. Calculate the average marks of the students.
3. Find the highest English marks.
4. Find the lowest Maths marks.
5. Count the number of numerical entries in the Computer column.
6. Format the table with headings, borders, and appropriate alignment.

### 14. Keyboard Shortcuts

| Shortcut | Function |
|---|---|
| `=` | Start a formula |
| `Alt + =` | Insert AutoSum |
| `F2` | Edit the active cell |
| `Ctrl + C` | Copy |
| `Ctrl + V` | Paste |
| `Ctrl + Z` | Undo |
| `Ctrl + Enter` | Enter the same value in selected cells |

### 15. Student Assessment – MCQs

**Q1. Which symbol is used to start an Excel formula?**

A. +  
B. =  
C. *  
D. #

**Correct Answer:** B. =

**Q2. Which function adds numbers?**

A. COUNT  
B. MAX  
C. SUM  
D. MIN

**Correct Answer:** C. SUM

**Q3. Which function calculates the average?**

A. AVERAGE  
B. SUM  
C. COUNT  
D. MAX

**Correct Answer:** A. AVERAGE

**Q4. Which operator is used for multiplication?**

A. /  
B. +  
C. *  
D. -

**Correct Answer:** C. *

**Q5. What does `=MAX(A1:A10)` do?**

A. Adds all values  
B. Finds the largest value  
C. Finds the smallest value  
D. Counts cells

**Correct Answer:** B. Finds the largest value

### 16. Homework

1. Define an Excel formula.
2. Define an Excel function.
3. Write five examples of Excel formulas.
4. Explain the difference between SUM and AVERAGE.
5. Create a student marksheet with five students and calculate their total marks.
6. Find the highest and lowest marks using Excel functions.
7. Explain any three common Excel formula errors.

### 17. Lesson Summary

In this lesson, students learned:

- The meaning of formulas and functions.
- How to create formulas using the equal sign.
- Mathematical operators.
- Cell references in calculations.
- SUM, AVERAGE, MAX, MIN, and COUNT functions.
- How to use AutoSum.
- Common Excel formula errors.

**Next Lesson:** Lesson 02 – Relative, Absolute and Mixed Cell References in Excel.
