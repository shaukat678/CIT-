# Microsoft Excel – Beginner Level

# Lesson 04: Working with Rows, Columns and Cells

## 1. Learning Objectives

After completing this lesson, students will be able to:

- Understand rows, columns and cells in Excel.
- Select individual cells and multiple cells.
- Select entire rows and columns.
- Insert new rows and columns.
- Delete rows and columns.
- Hide and unhide rows and columns.
- Adjust row height and column width.
- Merge and unmerge cells.
- Understand cell addresses and cell ranges.
- Use keyboard shortcuts for cell navigation and selection.

---

## 2. Introduction

Microsoft Excel organizes information using rows, columns and cells.

These three components form the basic structure of an Excel worksheet.

Users can enter text, numbers, dates and formulas into cells.

Rows and columns help arrange information in a structured format.

For example, a teacher can create a student marksheet where:

- Student names are entered in one column.
- Subjects are entered in separate columns.
- Each student's marks are entered in individual cells.
- Each student record is organized in a separate row.

---

## 3. Understanding Rows

### Definition

A row is a horizontal arrangement of cells in an Excel worksheet.

Rows are identified by numbers displayed on the left side of the worksheet.

Examples:

- Row 1
- Row 2
- Row 3
- Row 4
- Row 5

### Important Information

- Rows run horizontally from left to right.
- Rows are identified by numbers.
- Excel contains 1,048,576 rows in each worksheet.

### Example

| A | B | C |
|---|---|---|
| Name | Class | City |
| Ali | 10th | Karachi |
| Ahmed | 9th | Lahore |
| Sara | 10th | Islamabad |

In this example:

- Row 1 contains the column headings.
- Row 2 contains Ali's information.
- Row 3 contains Ahmed's information.
- Row 4 contains Sara's information.

---

## 4. Understanding Columns

### Definition

A column is a vertical arrangement of cells in an Excel worksheet.

Columns are identified by letters displayed at the top of the worksheet.

Examples:

- Column A
- Column B
- Column C
- Column D

### Important Information

- Columns run vertically from top to bottom.
- Columns are identified by letters.
- Excel contains 16,384 columns in each worksheet.
- The last column is XFD.

### Example

| A | B | C |
|---|---|---|
| Name | Class | City |
| Ali | 10th | Karachi |
| Ahmed | 9th | Lahore |
| Sara | 10th | Islamabad |

In this example:

- Column A contains student names.
- Column B contains class information.
- Column C contains city names.

---

## 5. Understanding Cells

### Definition

A cell is the intersection of a row and a column.

It is the basic unit used to store information in Excel.

Every cell has a unique address.

### Examples

| Cell Address | Meaning |
|---|---|
| A1 | Column A, Row 1 |
| B2 | Column B, Row 2 |
| C3 | Column C, Row 3 |
| D5 | Column D, Row 5 |
| E10 | Column E, Row 10 |

### Important Point

A cell address consists of a column letter followed by a row number.

For example:

`B5`

This means Column B and Row 5.

---

## 6. Selecting a Single Cell

Selecting a cell means making it the active cell so that you can enter or edit information.

### Steps

1. Open an Excel worksheet.
2. Move the mouse pointer to the required cell.
3. Click the cell.
4. The selected cell will display an outline.
5. Its address will appear in the Name Box.

### Example

Click cell C5.

The Name Box will display:

`C5`

You can now enter information into that cell.

---

## 7. Selecting Multiple Cells

Excel allows users to select multiple cells at the same time.

This is useful when applying formatting, deleting data or performing other operations.

### Method 1: Using the Mouse

1. Click the first cell.
2. Hold the left mouse button.
3. Drag across the required cells.
4. Release the mouse button.

### Method 2: Using Shift

1. Click the first cell.
2. Hold Shift.
3. Click the last cell.
4. Excel selects the range between both cells.

### Example

Select cells A1 to C5.

The selected range is:

`A1:C5`

---

## 8. Understanding Cell Ranges

### Definition

A cell range is a group of two or more cells selected together.

A range is written using the first cell address, followed by a colon, and then the last cell address.

### Examples

| Range | Description |
|---|---|
| A1:A5 | Five cells in Column A |
| A1:C1 | Three cells in Row 1 |
| A1:C5 | A rectangular range of cells |
| B2:D6 | A range from B2 to D6 |
| A1:A10 | Ten cells in Column A |

### Example

Consider the following worksheet:

| A | B | C |
|---|---|---|
| Name | English | Maths |
| Ali | 75 | 80 |
| Ahmed | 70 | 85 |
| Sara | 90 | 95 |

The range `A1:C4` contains all the displayed information.

### Important Point

The colon `:` is used to represent a continuous cell range.

---

## 9. Selecting an Entire Row

Selecting an entire row means selecting all cells across that row.

### Method 1: Using the Mouse

1. Move the pointer to the row number on the left.
2. Click the required row number.
3. The entire row will be selected.

### Method 2: Using the Keyboard

Select any cell in the required row and press:

`Shift + Space`

### Example

If you want to select Row 5:

1. Click any cell in Row 5.
2. Press Shift + Space.

Excel selects the entire fifth row.

---

## 10. Selecting an Entire Column

Selecting an entire column means selecting all cells from top to bottom in that column.

### Method 1: Using the Mouse

1. Move the pointer to the column letter.
2. Click the required column letter.
3. The entire column will be selected.

### Method 2: Using the Keyboard

Select any cell in the required column and press:

`Ctrl + Space`

### Example

If you want to select Column B:

1. Click any cell in Column B.
2. Press Ctrl + Space.

Excel selects the entire second column.

---

## 11. Inserting a New Row

Inserting a row means adding a new horizontal row into a worksheet.

### Method 1: Using the Right-Click Menu

1. Select the row number where you want to insert a new row.
2. Right-click the selected row.
3. Select Insert.
4. A new row will be inserted above the selected row.

### Method 2: Using the Home Tab

1. Select the required row.
2. Click the Home tab.
3. Locate the Cells group.
4. Click Insert.
5. Select Insert Sheet Rows.

### Method 3: Using the Keyboard

Select a row and press:

`Ctrl + Shift + +`

On some keyboards, use Ctrl + Shift + =.

### Example

Original data:

| Student |
|---|
| Ali |
| Ahmed |
| Sara |

Insert a new row above Ahmed.

Updated data:

| Student |
|---|
| Ali |
| New Student |
| Ahmed |
| Sara |

---

## 12. Inserting a New Column

Inserting a column means adding a new vertical column into a worksheet.

### Method 1: Using the Right-Click Menu

1. Select the required column letter.
2. Right-click the selected column.
3. Select Insert.
4. Excel inserts a new column to the left.

### Method 2: Using the Home Tab

1. Select the required column.
2. Click Home.
3. Click Insert.
4. Select Insert Sheet Columns.

### Method 3: Using the Keyboard

Select a column and press:

`Ctrl + Shift + +`

### Example

Original data:

| Name | English | Maths |
|---|---:|---:|
| Ali | 75 | 80 |
| Ahmed | 70 | 85 |

Insert a new column before English.

Updated structure:

| Name | Science | English | Maths |
|---|---:|---:|---:|
| Ali | | 75 | 80 |
| Ahmed | | 70 | 85 |

---

## 13. Deleting Rows

Deleting a row means removing the entire selected row from the worksheet.

### Steps

1. Select the row number.
2. Right-click the selected row.
3. Select Delete.

Alternatively:

1. Select the row.
2. Go to Home.
3. Click Delete.
4. Select Delete Sheet Rows.

### Important Point

Deleting a row removes its cells and shifts the rows below it upward.

---

## 14. Deleting Columns

Deleting a column means removing the entire selected column from the worksheet.

### Steps

1. Select the column letter.
2. Right-click the selected column.
3. Select Delete.

Alternatively:

1. Select the column.
2. Go to Home.
3. Click Delete.
4. Select Delete Sheet Columns.

### Important Point

Deleting a column removes its cells and shifts the columns to its right toward the left.

---

## 15. Hiding Rows

Hiding a row means temporarily making it invisible without deleting its contents.

### Steps

1. Select the required row.
2. Right-click the row number.
3. Select Hide.

The selected row will disappear from view.

### Example

If Row 5 is hidden, the visible row numbers may appear as:

1, 2, 3, 4, 6, 7.

The data in Row 5 remains in the worksheet.

---

## 16. Unhiding Rows

Unhiding a row means making a previously hidden row visible again.

### Steps

1. Select the rows immediately above and below the hidden row.
2. Right-click the selected rows.
3. Select Unhide.

Alternatively:

1. Go to Home.
2. Click Format.
3. Select Hide & Unhide.
4. Select Unhide Rows.

---

## 17. Hiding Columns

Hiding a column means temporarily making it invisible without deleting its contents.

### Steps

1. Select the required column.
2. Right-click the column letter.
3. Select Hide.

The selected column will disappear from view.

### Example

If Column B is hidden, the visible columns may appear as:

A, C, D, E.

The information in Column B remains stored.

---

## 18. Unhiding Columns

Unhiding a column means displaying a previously hidden column.

### Steps

1. Select the columns immediately before and after the hidden column.
2. Right-click the selection.
3. Select Unhide.

Alternatively:

1. Go to Home.
2. Click Format.
3. Select Hide & Unhide.
4. Select Unhide Columns.

---

## 19. Adjusting Column Width

Column Width determines the horizontal size of a column.

Sometimes data may not fit properly inside a column.

Users can increase or decrease the column width according to their requirements.

### Method 1: Using the Mouse

1. Move the pointer between two column headings.
2. The pointer changes into a resizing symbol.
3. Click and drag left or right.
4. Release the mouse button.

### Method 2: Using AutoFit

AutoFit automatically adjusts the column width according to its contents.

Steps:

1. Select the required column.
2. Go to Home.
3. Click Format.
4. Select AutoFit Column Width.

### Method 3: Double-Click

1. Move the pointer between two column headings.
2. Double-click the boundary.
3. Excel automatically adjusts the column width.

### Method 4: Using Column Width

1. Select the required column.
2. Go to Home.
3. Click Format.
4. Select Column Width.
5. Enter the required value.
6. Click OK.

---

## 20. Adjusting Row Height

Row Height determines the vertical size of a row.

Users can increase or decrease row height according to the contents.

### Method 1: Using the Mouse

1. Move the pointer between two row numbers.
2. Click and drag upward or downward.
3. Release the mouse button.

### Method 2: Using AutoFit

1. Select the required row.
2. Go to Home.
3. Click Format.
4. Select AutoFit Row Height.

### Method 3: Using Row Height

1. Select the required row.
2. Go to Home.
3. Click Format.
4. Select Row Height.
5. Enter the required value.
6. Click OK.

---

## 21. Merging Cells

Merging cells means combining two or more adjacent cells into one larger cell.

It is commonly used to create headings and titles.

### Example

Suppose cells A1, B1 and C1 need to be combined to create a single heading.

### Steps

1. Select cells A1:C1.
2. Go to the Home tab.
3. Locate the Alignment group.
4. Click Merge & Center.

Excel combines the selected cells and centers the content.

### Types of Merge Options

| Option | Description |
|---|---|
| Merge & Center | Combines selected cells and centers the content |
| Merge Across | Merges cells horizontally within each selected row |
| Merge Cells | Combines selected cells without centering |
| Unmerge Cells | Separates previously merged cells |

### Important Warning

When merging cells containing multiple values, Excel generally keeps only the upper-left cell's content and removes the other contents.

Always check the data before merging.

---

## 22. Unmerging Cells

Unmerging means separating previously merged cells.

### Steps

1. Select the merged cell.
2. Go to Home.
3. Click the Merge & Center dropdown.
4. Select Unmerge Cells.

The original cell structure will be restored.

Note that unmerging does not restore contents that were discarded during the original merge.

---

## 23. Understanding Cell Address and Range Reference

A cell address identifies the location of a specific cell.

A range reference identifies a group of cells.

### Examples

| Reference | Meaning |
|---|---|
| A1 | One cell |
| B5 | One cell |
| A1:A10 | A vertical range |
| A1:D1 | A horizontal range |
| A1:D10 | A rectangular range |
| A:A | Entire Column A |
| 1:1 | Entire Row 1 |
| A:C | Entire Columns A through C |
| 1:5 | Entire Rows 1 through 5 |

### Practical Example

If you want to select all student names from A2 to A20, use:

`A2:A20`

If you want to select marks from B2 to D20, use:

`B2:D20`

---

## 24. Important Keyboard Shortcuts

| Shortcut | Function |
|---|---|
| Shift + Space | Select entire row |
| Ctrl + Space | Select entire column |
| Ctrl + Shift + + | Insert cells, rows or columns |
| Ctrl + - | Delete selected cells, rows or columns |
| Ctrl + A | Select current data region; press again for broader selection |
| Ctrl + Home | Move to cell A1 |
| Ctrl + End | Move to the last used cell |
| Ctrl + Arrow Key | Move to the edge of a data region |
| Shift + Arrow Key | Extend selection |
| Ctrl + Shift + Arrow Key | Extend selection to the edge of a data region |
| Alt + H + O + I | AutoFit Column Width |
| Alt + H + O + A | AutoFit Row Height |

---

## 25. Practical Classroom Activity

### Activity: Create a Student Marksheet Structure

**Objective:** Learn how to manage rows, columns and cells.

### Step 1: Create a Worksheet

Open Excel and create a blank workbook.

Save it as:

`Student_Marksheet.xlsx`

### Step 2: Enter the Following Information

| Roll No | Student Name | English | Maths | Science |
|---|---|---:|---:|---:|
| 101 | Ali | 75 | 80 | 85 |
| 102 | Ahmed | 70 | 85 | 78 |
| 103 | Sara | 90 | 95 | 92 |
| 104 | Usman | 65 | 75 | 80 |
| 105 | Ayesha | 88 | 91 | 94 |

### Step 3: Perform the Following Operations

1. Select cell A1.
2. Select the entire second row.
3. Select the entire third column.
4. Select the range A1:E6.
5. Insert a new row above Row 3.
6. Insert a new column before Column C.
7. Delete the newly inserted row.
8. Delete the newly inserted column.
9. Hide Row 4.
10. Unhide Row 4.
11. Hide Column D.
12. Unhide Column D.
13. Adjust the width of Column B.
14. Apply AutoFit to all used columns.
15. Increase the height of Row 1.
16. Merge cells A1:E1 and enter the heading:

`STUDENT MARKSHEET`

17. Unmerge the heading cells.
18. Save the workbook.

---

## 26. Student Assessment

### Part A: Short Questions

1. What is a row in Excel?
2. What is a column in Excel?
3. What is a cell?
4. How many rows are available in a modern Excel worksheet?
5. How many columns are available in a modern Excel worksheet?
6. What is a cell range?
7. How can we select an entire row?
8. How can we select an entire column?
9. What is the purpose of AutoFit?
10. What is the difference between hiding and deleting a row?
11. What is Merge & Center?
12. How can we unmerge cells?

### Part B: Multiple Choice Questions

**Q1. Rows in Excel are identified by:**

A. Letters  
B. Numbers  
C. Symbols  
D. Colors

**Q2. Columns in Excel are identified by:**

A. Numbers  
B. Letters  
C. Dates  
D. Formulas

**Q3. Which shortcut selects an entire row?**

A. Ctrl + Space  
B. Shift + Space  
C. Ctrl + S  
D. Alt + Enter

**Q4. Which shortcut selects an entire column?**

A. Ctrl + Space  
B. Shift + Space  
C. Ctrl + N  
D. Ctrl + O

**Q5. What does A1:C5 represent?**

A. One cell  
B. A worksheet  
C. A cell range  
D. A workbook

**Q6. Which feature automatically adjusts column width?**

A. Merge Cells  
B. AutoFit Column Width  
C. Hide  
D. Delete

**Q7. Which option combines selected cells and centers the content?**

A. Wrap Text  
B. Merge & Center  
C. AutoFit  
D. Format Painter

**Q8. What happens when a row is hidden?**

A. Its data is permanently deleted.  
B. Its data remains but is not visible.  
C. The workbook closes.  
D. The worksheet is deleted.

**Q9. Which shortcut moves the active cell to A1?**

A. Ctrl + End  
B. Ctrl + Home  
C. Ctrl + F  
D. Ctrl + P

**Q10. Which Excel column comes last in a standard worksheet?**

A. Z  
B. AZ  
C. XFD  
D. XYZ

---

## 27. Homework

### Theoretical Assignment

1. Define rows, columns and cells.
2. Explain the difference between a cell address and a cell range.
3. Write five examples of cell ranges.
4. Explain how to insert and delete rows.
5. Explain how to hide and unhide columns.
6. What is the purpose of AutoFit?
7. Explain the different Merge options.

### Practical Assignment

Create an Excel worksheet named:

`Employee_Records.xlsx`

Enter the following information:

| Employee ID | Employee Name | Department | Salary | City |
|---|---|---|---:|---|
| 101 | Ali | IT | 50000 | Karachi |
| 102 | Ahmed | HR | 45000 | Lahore |
| 103 | Sara | Finance | 60000 | Islamabad |
| 104 | Usman | Marketing | 55000 | Multan |
| 105 | Ayesha | IT | 65000 | Hyderabad |

Complete the following tasks:

1. Select all employee records.
2. Select the Salary column.
3. Select the first employee's complete row.
4. Insert a new column named Joining Date.
5. Insert a new row for another employee.
6. Delete the newly inserted row.
7. Hide the City column.
8. Unhide the City column.
9. Apply AutoFit to all columns.
10. Adjust the heading row height.
11. Merge cells A1:E1 and add the title Employee Records.
12. Save the workbook.

---

## 28. Lesson Summary

In this lesson, students learned:

- The structure of rows, columns and cells.
- Selecting individual and multiple cells.
- Selecting entire rows and columns.
- Inserting and deleting rows.
- Inserting and deleting columns.
- Hiding and unhiding rows and columns.
- Adjusting row height and column width.
- Using AutoFit.
- Merging and unmerging cells.
- Understanding cell addresses and ranges.
- Using keyboard shortcuts for navigation and selection.

### Key Takeaway

Rows, columns and cells are the foundation of every Excel worksheet. Understanding how to select, insert, delete, format and manage them helps users create organized and professional spreadsheets.

---

**End of Lesson 04**
