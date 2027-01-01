# Microsoft Excel – Intermediate Level
## Lesson 02: Relative, Absolute and Mixed Cell References

### 1. Introduction

In Microsoft Excel, cell references are used in formulas to identify the cells containing the required data.

When a formula is copied from one cell to another, Excel may automatically change its cell references.

There are three main types of cell references:

1. Relative Cell Reference
2. Absolute Cell Reference
3. Mixed Cell Reference

Understanding these references helps students create formulas that work correctly when copied across rows and columns.

### 2. Learning Objectives

By the end of this lesson, students will be able to:

1. Understand cell references in Excel.
2. Explain relative cell references.
3. Explain absolute cell references.
4. Explain mixed cell references.
5. Identify the dollar sign (`$`) in cell references.
6. Use the F4 key to change reference types.
7. Apply different references in practical calculations.

### 3. What Is a Cell Reference?

A cell reference is the address of a cell in an Excel worksheet.

It consists of a column letter and a row number.

**Examples:**

| Cell Reference | Meaning |
|---|---|
| A1 | Column A, Row 1 |
| B5 | Column B, Row 5 |
| C10 | Column C, Row 10 |
| D20 | Column D, Row 20 |

**Example formula:**

```excel
=A1+B1
```

This formula adds the values stored in cells A1 and B1.

### 4. Relative Cell Reference

A relative cell reference changes automatically when a formula is copied to another cell.

It is the default type of cell reference in Excel.

**Example:**

Suppose the worksheet contains:

| A | B | C |
|---:|---:|---:|
| 10 | 20 | `=A1+B1` |
| 15 | 25 | |
| 30 | 40 | |

In cell C1, enter:

```excel
=A1+B1
```

The result will be 30.

Now copy the formula from C1 to C2.

Excel automatically changes the formula to:

```excel
=A2+B2
```

The result will be 40.

When copied to C3, the formula becomes:

```excel
=A3+B3
```

The result will be 70.

**Important:** Relative references change according to the new position of the formula.

### 5. Absolute Cell Reference

An absolute cell reference remains fixed when a formula is copied to another cell.

A dollar sign (`$`) is used before the column letter and row number.

**Example:**

```excel
=$A$1
```

Here:

- `$A` locks column A.
- `$1` locks row 1.

Both the column and row remain fixed.

**Practical Example:**

Suppose cell B1 contains a tax rate of 10%.

| A | B | C |
|---|---:|---:|
| Product Price | Tax Rate | Tax Amount |
| 1000 | 10% | |
| 2000 | | |
| 3000 | | |

Enter this formula in C2:

```excel
=A2*$B$1
```

Copy the formula down to C3 and C4.

The formulas will be:

```excel
=A3*$B$1
=A4*$B$1
```

The reference `$B$1` remains fixed, while A2 changes according to the row.

**Important:** Absolute references are useful when a formula must always use the same cell, such as a tax rate, discount rate, or commission rate.

### 6. Mixed Cell Reference

A mixed cell reference locks either the column or the row, but not both.

There are two types:

**A. Absolute Column, Relative Row**

```excel
=$A1
```

- Column A remains fixed.
- Row number can change.

**B. Relative Column, Absolute Row**

```excel
=A$1
```

- Column can change.
- Row 1 remains fixed.

### 7. Difference Between the Three References

| Reference Type | Example | Column | Row |
|---|---|---|---|
| Relative | A1 | Changes | Changes |
| Absolute | $A$1 | Fixed | Fixed |
| Mixed | $A1 | Fixed | Changes |
| Mixed | A$1 | Changes | Fixed |

### 8. Using the F4 Key

The F4 key can be used while editing a formula to cycle through cell reference types.

**Steps:**

1. Select a cell containing a formula or begin entering a formula.
2. Place the cursor on the cell reference in the formula.
3. Press F4.
4. Excel cycles through the reference options.

For example, the reference changes in this order:

```text
A1
$A$1
A$1
$A1
A1
```

**Note:** On some laptops, you may need to press `Fn + F4`, depending on the keyboard settings.

### 9. Practical Example 1: Calculating Student Marks

Create the following table:

| Student | English | Maths | Science | Total |
|---|---:|---:|---:|---:|
| Ali | 75 | 80 | 85 | |
| Sara | 90 | 88 | 92 | |
| Ahmed | 65 | 70 | 75 | |
| Ayesha | 80 | 85 | 90 | |

In cell E2, enter:

```excel
=SUM(B2:D2)
```

Copy the formula down to the remaining students.

**Question:** Which type of cell reference is being used?

**Answer:** Relative cell reference.

The row numbers change automatically when the formula is copied down.

### 10. Practical Example 2: Calculating Discounts

Create the following table:

| Product | Price | Discount Rate | Discount Amount |
|---|---:|---:|---:|
| Laptop | 50000 | 10% | |
| Printer | 20000 | | |
| Keyboard | 5000 | | |
| Mouse | 2000 | | |

Assume the discount rate is stored in cell C2.

In D2, enter:

```excel
=B2*$C$2
```

Copy the formula down after placing the discount rate in a separate fixed cell, such as F1, if the same rate applies to every product.

For that layout, use:

```excel
=B2*$F$1
```

The reference to F1 will remain fixed when copied down.

### 11. Practical Example 3: Creating a Multiplication Table

Mixed references are useful when creating a multiplication table.

Enter numbers 1 to 5 across row 1, starting from B1, and numbers 1 to 5 down column A, starting from A2.

In cell B2, enter:

```excel
=$A2*B$1
```

Copy the formula across and down to complete the table.

**Explanation:**

- `$A2` keeps column A fixed while allowing the row to change.
- `B$1` keeps row 1 fixed while allowing the column to change.

### 12. Common Mistakes

| Mistake | Explanation |
|---|---|
| Forgetting the dollar sign | A reference may change when copied. |
| Locking the wrong cell | The formula may use an incorrect reference. |
| Using absolute references everywhere | Some calculations need references to change. |
| Copying formulas without checking | Incorrect results may go unnoticed. |
| Confusing `$A1` with `A$1` | They lock different parts of the reference. |

### 13. Classroom Practical Activity

**Activity: Create a Sales Commission Sheet**

Create the following worksheet:

| Salesperson | Sales Amount | Commission Rate | Commission |
|---|---:|---:|---:|
| Ali | 50000 | | |
| Sara | 70000 | | |
| Ahmed | 40000 | | |
| Ayesha | 90000 | | |
| Hamza | 60000 | | |

Enter a commission rate of 5% in cell F1.

**Tasks:**

1. Calculate commission using an absolute cell reference.
2. Copy the formula to all salespeople.
3. Check whether the reference to F1 remains fixed.
4. Change the commission rate in F1 to 7%.
5. Observe how all commission amounts update automatically.

**Formula:**

```excel
=B2*$F$1
```

### 14. Keyboard Shortcuts

| Shortcut | Function |
|---|---|
| F4 | Change cell reference type while editing a formula |
| Ctrl + C | Copy |
| Ctrl + V | Paste |
| Ctrl + Z | Undo |
| F2 | Edit active cell |
| Ctrl + D | Fill Down |

### 15. Student Assessment – MCQs

**Q1. Which reference changes when copied to another cell?**

A. Absolute  
B. Relative  
C. Fixed  
D. Locked  

**Correct Answer:** B. Relative

**Q2. Which symbol is used to lock a cell reference?**

A. #  
B. @  
C. $  
D. &  

**Correct Answer:** C. $

**Q3. What does `$A$1` represent?**

A. Relative reference  
B. Absolute reference  
C. Mixed reference  
D. Invalid reference  

**Correct Answer:** B. Absolute reference

**Q4. What does `$A1` represent?**

A. Column A is fixed  
B. Row 1 is fixed  
C. Both are fixed  
D. Neither is fixed  

**Correct Answer:** A. Column A is fixed

**Q5. Which key is commonly used to change cell reference types?**

A. F1  
B. F2  
C. F4  
D. F12  

**Correct Answer:** C. F4

### 16. Homework

1. Define cell reference.
2. Explain relative cell reference with an example.
3. Explain absolute cell reference with an example.
4. What is a mixed cell reference?
5. Explain the difference between `$A1` and `A$1`.
6. Write the formula for calculating commission using an absolute reference.
7. Create a multiplication table using mixed references.

### 17. Lesson Summary

In this lesson, students learned:

- The meaning of cell references.
- Relative cell references.
- Absolute cell references.
- Mixed cell references.
- The use of the dollar sign (`$`).
- How to use the F4 key.
- Practical applications in marksheets, discounts, commission calculations, and multiplication tables.

**Remember:** Relative references change, absolute references remain fixed, and mixed references lock either the row or the column.

### Next Lesson

**Lesson 03 – Mathematical and Statistical Functions in Excel**

Topics will include SUM, SUMIF, SUMIFS, AVERAGE, AVERAGEIF, COUNT, COUNTA, COUNTIF, MAX, MIN, ROUND, and practical calculations.
