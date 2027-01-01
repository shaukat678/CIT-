# Microsoft Excel – Intermediate Level
## Lesson 03: Mathematical and Statistical Functions in Excel

### 1. Introduction

Microsoft Excel provides many built-in mathematical and statistical functions that help users perform calculations quickly and accurately.

These functions are commonly used in:

- Student marksheets
- Salary sheets
- Business reports
- Sales records
- Attendance sheets
- Financial calculations
- Data analysis

In this lesson, students will learn how to use important mathematical and statistical functions.

### 2. Learning Objectives

By the end of this lesson, students will be able to:

1. Understand mathematical and statistical functions.
2. Use SUM and SUMIF.
3. Use SUMIFS for multiple conditions.
4. Calculate averages using AVERAGE and AVERAGEIF.
5. Count cells using COUNT, COUNTA, COUNTBLANK, COUNTIF, and COUNTIFS.
6. Find the highest and lowest values.
7. Round numerical values using ROUND, ROUNDUP, and ROUNDDOWN.
8. Apply functions to practical datasets.

### 3. What Are Mathematical and Statistical Functions?

**Mathematical functions** perform calculations such as addition, rounding, and other numerical operations.

**Statistical functions** help analyze numerical data, such as finding averages, counting values, and identifying the highest or lowest values.

### 4. SUM Function

The SUM function adds numerical values from selected cells.

**Syntax:**

```excel
=SUM(number1, [number2], ...)
```

**Example:**

| A | Marks |
|---|---:|
| 1 | 70 |
| 2 | 80 |
| 3 | 90 |
| 4 | 60 |
| 5 | 85 |

Formula:

```excel
=SUM(B1:B5)
```

**Result: 385**

**Practical Uses:**

- Adding student marks.
- Calculating total sales.
- Calculating total expenses.
- Adding monthly income.

### 5. SUMIF Function

The SUMIF function adds values that meet one specified condition.

**Syntax:**

```excel
=SUMIF(range, criteria, [sum_range])
```

**Explanation:**

- `range`: Cells checked against the condition.
- `criteria`: The condition to apply.
- `sum_range`: Cells containing the numbers to add.

**Example:**

| Product | Category | Sales |
|---|---|---:|
| Laptop | Electronics | 50000 |
| Chair | Furniture | 10000 |
| Mobile | Electronics | 30000 |
| Table | Furniture | 15000 |
| Printer | Electronics | 20000 |

To calculate total sales for Electronics:

```excel
=SUMIF(B2:B6,"Electronics",C2:C6)
```

**Result: 100000**

### 6. SUMIFS Function

The SUMIFS function adds values that meet multiple conditions.

**Syntax:**

```excel
=SUMIFS(sum_range, criteria_range1, criteria1, [criteria_range2, criteria2], ...)
```

**Example:**

Using the previous sales table, calculate total sales for Electronics with sales greater than 25000.

```excel
=SUMIFS(C2:C6,B2:B6,"Electronics",C2:C6,">25000")
```

**Result: 80000**

**Difference between SUMIF and SUMIFS:**

| SUMIF | SUMIFS |
|---|---|
| Applies one condition. | Applies multiple conditions. |
| Criteria comes before sum_range. | Sum_range comes first. |
| Used for simple conditional totals. | Used for more detailed conditional totals. |

### 7. AVERAGE Function

The AVERAGE function calculates the arithmetic mean of numerical values.

**Syntax:**

```excel
=AVERAGE(number1, [number2], ...)
```

**Example:**

| Student | Marks |
|---|---:|
| Ali | 70 |
| Sara | 80 |
| Ahmed | 90 |
| Ayesha | 60 |

Formula:

```excel
=AVERAGE(B2:B5)
```

**Result: 75**

**Important:** AVERAGE ignores blank cells and text entries in referenced cells, but includes numerical zeros.

### 8. AVERAGEIF Function

AVERAGEIF calculates the average of values that meet one condition.

**Syntax:**

```excel
=AVERAGEIF(range, criteria, [average_range])
```

**Example:**

| Student | Class | Marks |
|---|---|---:|
| Ali | A | 80 |
| Sara | B | 90 |
| Ahmed | A | 70 |
| Ayesha | B | 85 |

To calculate the average marks of Class A:

```excel
=AVERAGEIF(B2:B5,"A",C2:C5)
```

**Result: 75**

### 9. COUNT Function

COUNT counts cells containing numerical values.

**Syntax:**

```excel
=COUNT(value1, [value2], ...)
```

**Example:**

| A |
|---|
| 10 |
| 20 |
| Ali |
| 30 |
| Blank |

Formula:

```excel
=COUNT(A1:A5)
```

**Result: 3**

### 10. COUNTA Function

COUNTA counts all non-empty cells, including cells containing text, numbers, or other values.

**Syntax:**

```excel
=COUNTA(value1, [value2], ...)
```

Example:

```excel
=COUNTA(A1:A5)
```

If three cells contain numbers and one contains a name, the result is 4.

### 11. COUNTBLANK Function

COUNTBLANK counts empty cells in a selected range.

**Syntax:**

```excel
=COUNTBLANK(range)
```

Example:

```excel
=COUNTBLANK(A1:A10)
```

This counts the blank cells in A1 through A10.

### 12. COUNTIF Function

COUNTIF counts cells that meet one specified condition.

**Syntax:**

```excel
=COUNTIF(range, criteria)
```

**Example:**

| Student | Result |
|---|---|
| Ali | Pass |
| Sara | Pass |
| Ahmed | Fail |
| Ayesha | Pass |
| Hamza | Fail |

To count students who passed:

```excel
=COUNTIF(B2:B6,"Pass")
```

**Result: 3**

Other examples:

Count marks greater than 80:

```excel
=COUNTIF(C2:C10,">80")
```

Count cells containing the word Ali:

```excel
=COUNTIF(A2:A10,"Ali")
```

### 13. COUNTIFS Function

COUNTIFS counts cells or records that meet multiple conditions.

**Syntax:**

```excel
=COUNTIFS(criteria_range1, criteria1, [criteria_range2, criteria2], ...)
```

**Example:**

| Student | Class | Result |
|---|---|---|
| Ali | A | Pass |
| Sara | B | Pass |
| Ahmed | A | Fail |
| Ayesha | A | Pass |
| Hamza | B | Fail |

To count students in Class A who passed:

```excel
=COUNTIFS(B2:B6,"A",C2:C6,"Pass")
```

**Result: 2**

### 14. MAX Function

MAX identifies the largest numerical value in a range.

**Syntax:**

```excel
=MAX(number1, [number2], ...)
```

Example:

```excel
=MAX(B2:B10)
```

If the values are 45, 60, 85, 70, and 90, the result is **90**.

### 15. MIN Function

MIN identifies the smallest numerical value in a range.

**Syntax:**

```excel
=MIN(number1, [number2], ...)
```

Example:

```excel
=MIN(B2:B10)
```

If the values are 45, 60, 85, 70, and 90, the result is **45**.

### 16. ROUND Function

ROUND rounds a number to a specified number of digits.

**Syntax:**

```excel
=ROUND(number, num_digits)
```

Examples:

| Formula | Result |
|---|---:|
| `=ROUND(15.678,2)` | 15.68 |
| `=ROUND(15.678,1)` | 15.7 |
| `=ROUND(15.678,0)` | 16 |
| `=ROUND(15.678,-1)` | 20 |

**Explanation:**

- Positive digits round to decimal places.
- Zero rounds to the nearest whole number.
- Negative digits round to positions to the left of the decimal point.

### 17. ROUNDUP Function

ROUNDUP always rounds a number away from zero.

**Syntax:**

```excel
=ROUNDUP(number, num_digits)
```

Example:

```excel
=ROUNDUP(12.341,2)
```

**Result: 12.35**

### 18. ROUNDDOWN Function

ROUNDDOWN always rounds a number towards zero.

**Syntax:**

```excel
=ROUNDDOWN(number, num_digits)
```

Example:

```excel
=ROUNDDOWN(12.349,2)
```

**Result: 12.34**

### 19. Difference Between ROUND, ROUNDUP and ROUNDDOWN

| Function | Purpose | Example | Result |
|---|---|---|---:|
| ROUND | Normal rounding | `=ROUND(12.346,2)` | 12.35 |
| ROUNDUP | Always away from zero | `=ROUNDUP(12.341,2)` | 12.35 |
| ROUNDDOWN | Always towards zero | `=ROUNDDOWN(12.349,2)` | 12.34 |

### 20. Practical Project: Student Result Analysis

Create the following worksheet:

| Roll No. | Student Name | English | Maths | Science | Total |
|---|---|---:|---:|---:|---:|
| 1 | Ali | 75 | 80 | 85 | |
| 2 | Sara | 90 | 88 | 92 | |
| 3 | Ahmed | 65 | 70 | 75 | |
| 4 | Ayesha | 80 | 85 | 90 | |
| 5 | Hamza | 70 | 75 | 80 | |

**Tasks and formulas:**

**Task 1: Calculate total marks**

In F2:

```excel
=SUM(C2:E2)
```

Copy down.

**Task 2: Calculate average English marks**

```excel
=AVERAGE(C2:C6)
```

**Task 3: Find the highest Maths marks**

```excel
=MAX(D2:D6)
```

**Task 4: Find the lowest Science marks**

```excel
=MIN(E2:E6)
```

**Task 5: Count students**

```excel
=COUNTA(B2:B6)
```

**Task 6: Count students with English marks above 75**

```excel
=COUNTIF(C2:C6,">75")
```

**Task 7: Calculate the total English marks**

```excel
=SUM(C2:C6)
```

**Task 8: Calculate the average total marks**

```excel
=AVERAGE(F2:F6)
```

### 21. Classroom Practical Activity

**Activity: Monthly Sales Report**

Create the following table:

| Salesperson | Department | January Sales | February Sales |
|---|---|---:|---:|
| Ali | Electronics | 30000 | 35000 |
| Sara | Furniture | 20000 | 25000 |
| Ahmed | Electronics | 40000 | 45000 |
| Ayesha | Furniture | 25000 | 30000 |
| Hamza | Electronics | 35000 | 40000 |

Students must:

1. Calculate total sales for each salesperson.
2. Calculate total January sales.
3. Calculate average February sales.
4. Find the highest January sales.
5. Find the lowest February sales.
6. Calculate total sales for the Electronics department using SUMIF.
7. Count the number of Electronics salespeople using COUNTIF.
8. Calculate the total sales for Electronics with January sales greater than 30000 using SUMIFS.

### 22. Common Mistakes

| Mistake | Explanation |
|---|---|
| Incorrect range | The formula may exclude required cells. |
| Missing quotation marks | Text criteria must usually be enclosed in quotation marks. |
| Incorrect function spelling | Excel may display a #NAME? error. |
| Wrong SUMIF argument order | SUMIF and SUMIFS have different argument orders. |
| Including text in numerical calculations | Some functions ignore text, while others may behave differently depending on the function. |
| Selecting the wrong range | The result may be incorrect even if the formula is valid. |

### 23. Keyboard Shortcuts

| Shortcut | Function |
|---|---|
| Alt + = | Insert AutoSum |
| F2 | Edit active cell |
| Ctrl + C | Copy |
| Ctrl + V | Paste |
| Ctrl + D | Fill Down |
| Ctrl + R | Fill Right |
| Ctrl + Z | Undo |

### 24. Student Assessment – MCQs

**Q1. Which function adds numerical values?**

A. COUNT  
B. SUM  
C. MAX  
D. MIN  

**Correct Answer:** B. SUM

**Q2. Which function calculates the average?**

A. AVERAGE  
B. SUM  
C. COUNT  
D. ROUND  

**Correct Answer:** A. AVERAGE

**Q3. Which function counts cells containing numbers?**

A. COUNTA  
B. COUNTBLANK  
C. COUNT  
D. SUM  

**Correct Answer:** C. COUNT

**Q4. Which function finds the largest value?**

A. MIN  
B. MAX  
C. AVERAGE  
D. COUNT  

**Correct Answer:** B. MAX

**Q5. Which function counts cells that meet one condition?**

A. SUM  
B. COUNT  
C. COUNTIF  
D. ROUND  

**Correct Answer:** C. COUNTIF

**Q6. Which function adds values based on multiple conditions?**

A. SUM  
B. SUMIF  
C. SUMIFS  
D. COUNTIFS  

**Correct Answer:** C. SUMIFS

**Q7. What is the result of `=ROUND(15.678,2)`?**

A. 15.67  
B. 15.68  
C. 16  
D. 15.6  

**Correct Answer:** B. 15.68

**Q8. Which function counts non-empty cells?**

A. COUNT  
B. COUNTA  
C. COUNTBLANK  
D. SUM  

**Correct Answer:** B. COUNTA

### 25. Homework

1. Define mathematical functions.
2. Define statistical functions.
3. Explain the difference between SUMIF and SUMIFS.
4. Explain the difference between COUNT and COUNTA.
5. What is the purpose of COUNTBLANK?
6. Write the syntax of AVERAGEIF.
7. Explain the difference between ROUND, ROUNDUP, and ROUNDDOWN.
8. Create a student marksheet for ten students and calculate:
   - Total marks
   - Average marks
   - Highest marks
   - Lowest marks
   - Number of students
   - Number of students scoring above 80

### 26. Lesson Summary

In this lesson, students learned:

- SUM and SUMIF functions.
- SUMIFS for multiple conditions.
- AVERAGE and AVERAGEIF.
- COUNT, COUNTA, and COUNTBLANK.
- COUNTIF and COUNTIFS.
- MAX and MIN.
- ROUND, ROUNDUP, and ROUNDDOWN.
- Practical applications in student results and sales reports.

**Remember:** Excel functions make calculations faster, reduce manual work, and help users analyze data accurately.

### Next Lesson

**Lesson 04 – Logical Functions in Excel: IF, AND and OR**

Topics will include:
1. Understanding logical functions.
2. IF function and its syntax.
3. Using IF for Pass and Fail results.
4. Nested IF statements.
5. AND function.
6. OR function.
7. Combining IF with AND and OR.
8. Practical grading and decision-making exercises.
