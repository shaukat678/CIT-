# Microsoft Excel – Beginner Level

# Lesson 05: Entering and Editing Data in Excel

## 1. Learning Objectives

After completing this lesson, students will be able to:

- Enter different types of data into Excel cells.
- Enter text, numbers, dates and times.
- Edit existing cell contents.
- Use the Formula Bar to edit information.
- Clear cell contents without deleting cells.
- Delete cells, rows and columns.
- Use Undo and Redo commands.
- Find specific information in a worksheet.
- Replace existing information.
- Copy and move cell contents.
- Enter multiple lines within a single cell.

---

## 2. Introduction to Data Entry

Data entry is the process of entering information into Excel cells.

Microsoft Excel allows users to enter different types of information, including:

- Text
- Numbers
- Dates
- Times
- Formulas
- Functions

For example, a teacher can create a student record sheet containing student names, roll numbers, examination dates and marks.

Excel provides several tools to enter, edit and manage this information efficiently.

---

## 3. Understanding Different Types of Data

Excel supports different types of cell contents.

### 3.1 Text Data

Text data consists of letters, words and combinations of characters.

Examples:

- Ali
- Ahmed
- Karachi
- Student Name
- Computer Science
- Employee ID

Text is commonly used for names, descriptions, categories and labels.

**Example:**

| A |
|---|
| Student Name |
| Ali |
| Ahmed |
| Sara |

### 3.2 Numerical Data

Numerical data consists of numbers that Excel can use in mathematical calculations.

Examples:

- 100
- 250
- 5000
- 75.5
- 99.25

Numerical data is used for:

- Marks
- Salaries
- Prices
- Quantities
- Expenses
- Percentages

**Example:**

| A |
|---:|
| 75 |
| 80 |
| 90 |
| 95 |

### 3.3 Date Data

Excel allows users to enter dates in different formats.

Examples:

- 01/01/2027
- 15/06/2027
- 25-Dec-2027

Excel recognizes supported date entries and stores dates as serial numbers internally.

The displayed appearance depends on the selected date format and regional settings.

**Example:**

| Student Name | Admission Date |
|---|---|
| Ali | 01/01/2027 |
| Ahmed | 15/02/2027 |
| Sara | 20/03/2027 |

### 3.4 Time Data

Excel also allows users to enter time values.

Examples:

- 08:00 AM
- 09:30 AM
- 12:45 PM
- 05:15 PM

Excel stores recognized time values as fractions of a day.

**Example:**

| Employee | Arrival Time |
|---|---|
| Ali | 08:00 AM |
| Ahmed | 08:30 AM |
| Sara | 09:00 AM |

### 3.5 Formula Data

A formula is an expression used to perform calculations in Excel.

Every formula begins with an equal sign (`=`).

Examples:

```excel
=10+20
=A1+B1
=A2*B2
```

Formulas will be explained in detail in upcoming lessons.

---

## 4. How to Enter Data into a Cell

Entering data into a cell is a simple process.

### Steps

1. Open Microsoft Excel.
2. Create a blank workbook.
3. Click the cell where you want to enter information.
4. Type the required data.
5. Press Enter.

**Example:**

Enter the following information:

| Cell | Data |
|---|---|
| A1 | Student Name |
| A2 | Ali |
| A3 | Ahmed |
| A4 | Sara |

### Important Point

After entering information and pressing Enter, Excel usually moves the active cell down by one row.

---

## 5. Different Ways to Confirm Data Entry

Excel provides different ways to confirm entered information.

| Key | Function |
|---|---|
| Enter | Confirm data and usually move down |
| Tab | Confirm data and move right |
| Shift + Enter | Confirm data and move up |
| Shift + Tab | Confirm data and move left |
| Esc | Cancel the current cell entry |

---

## 6. Editing Existing Cell Contents

Editing means modifying information that has already been entered into a cell.

For example:

Original value:

`Ali`

Updated value:

`Ali Ahmed`

Excel provides different methods to edit cell contents.

### Method 1: Double-Click the Cell

1. Select the cell.
2. Double-click it.
3. Place the cursor at the required position.
4. Modify the information.
5. Press Enter.

### Method 2: Using the Formula Bar

1. Select the required cell.
2. Click inside the Formula Bar.
3. Modify the existing content.
4. Press Enter.

### Method 3: Using the F2 Key

1. Select the required cell.
2. Press F2.
3. Edit the existing content.
4. Press Enter.

**Important Point:**

Typing directly into a selected cell replaces its existing contents. To modify part of the content, use F2 or the Formula Bar.

---

## 7. Clearing Cell Contents

Clearing cell contents means removing the information stored in a cell without deleting the cell itself.

### Method 1: Using the Delete Key

1. Select the cell.
2. Press the Delete key.

The cell's contents will be removed.

### Method 2: Using the Home Tab

1. Select the required cell or range.
2. Click Home.
3. Locate the Editing group.
4. Click Clear.
5. Select Clear Contents.

### Different Clear Options

Excel provides different clearing options.

| Option | Function |
|---|---|
| Clear All | Removes contents and formatting |
| Clear Contents | Removes values and formulas |
| Clear Formats | Removes cell formatting |
| Clear Comments and Notes | Removes comments and notes |
| Clear Hyperlinks | Removes hyperlinks |

**Important Point:**

The Delete key generally clears cell contents without removing the cell's formatting.

---

## 8. Difference Between Clearing Contents and Deleting Cells

These operations are different.

### Clearing Contents

Clearing contents removes information stored inside a cell but keeps the cell in its original position.

Example:

Before:

| A |
|---|
| Ali |
| Ahmed |
| Sara |

After clearing A2:

| A |
|---|
| Ali |
| |
| Sara |

### Deleting Cells

Deleting cells removes the selected cells and may shift surrounding cells to fill the space.

### Steps to Delete Cells

1. Select the required cell or range.
2. Right-click.
3. Select Delete.
4. Choose how the remaining cells should shift.
5. Click OK.

Available options may include:

- Shift cells left.
- Shift cells up.
- Entire row.
- Entire column.

---

## 9. Using Undo and Redo

Excel provides Undo and Redo commands to manage recent actions.

### 9.1 Undo

Undo reverses the most recent action.

Example:

If you accidentally delete some information, you may be able to restore it using Undo.

**Keyboard Shortcut:**

```text
Ctrl + Z
```

### 9.2 Redo

Redo repeats an action that was previously undone.

**Keyboard Shortcut:**

```text
Ctrl + Y
```

**Important Point:**

Undo and Redo are useful for correcting mistakes while working in Excel.

However, not every operation can necessarily be undone.

---

## 10. Finding Data in Excel

Find is used to locate specific information within a worksheet.

For example, a teacher may have a worksheet containing 500 student records and wants to find a particular student's name.

### Steps

1. Open the worksheet.
2. Press Ctrl + F.
3. Enter the required text.
4. Click Find Next.
5. Excel locates the matching information.

### Example

Search for:

`Ahmed`

Excel will locate matching cells containing Ahmed.

### Find Options

Excel provides additional search options, including:

- Searching within the current sheet or workbook.
- Searching by rows or columns.
- Searching formulas, values or notes.
- Matching case.
- Matching entire cell contents.

---

## 11. Replacing Data in Excel

Find and Replace allows users to search for existing information and replace it with new information.

### Example

Suppose a worksheet contains the city name:

`Karachi`

You want to replace it with:

`Islamabad`

### Steps

1. Press Ctrl + H.
2. Enter the existing text in Find what.
3. Enter the new text in Replace with.
4. Click Replace to change one matching entry.
5. Click Replace All to change all matching entries.

### Example

| Before | After |
|---|---|
| Karachi | Islamabad |
| Lahore | Lahore |
| Karachi | Islamabad |
| Multan | Multan |

**Important Point:**

Always review the search scope before selecting Replace All, because it may change multiple matching entries.

---

## 12. Copying Cell Contents

Copying means creating a duplicate of selected information.

The original information remains unchanged.

### Method 1: Using Keyboard Shortcuts

1. Select the cell or range.
2. Press Ctrl + C.
3. Select the destination cell.
4. Press Ctrl + V.

### Method 2: Using the Mouse

1. Select the required cell or range.
2. Right-click.
3. Select Copy.
4. Select the destination cell.
5. Right-click and select Paste.

### Example

Copy the value from A1 to B1.

Before:

| A | B |
|---|---|
| Ali | |

After:

| A | B |
|---|---|
| Ali | Ali |

---

## 13. Moving Cell Contents

Moving means transferring information from one location to another.

Unlike copying, moving does not keep the original contents in their original location.

### Method 1: Using Keyboard Shortcuts

1. Select the required cell or range.
2. Press Ctrl + X.
3. Select the destination cell.
4. Press Ctrl + V.

### Method 2: Using Drag and Drop

1. Select the cell or range.
2. Move the pointer to the border of the selection.
3. Drag the selection to the destination.
4. Release the mouse button.

### Important Difference

| Copy | Cut |
|---|---|
| Creates a duplicate. | Moves the selected information. |
| Original data remains. | Original location is cleared after a successful move. |
| Shortcut: Ctrl + C | Shortcut: Ctrl + X |

---

## 14. Entering Multiple Lines in a Single Cell

Excel allows users to enter multiple lines of text within one cell.

This is useful for entering addresses, descriptions and detailed information.

### Keyboard Shortcut

```text
Alt + Enter
```

### Steps

1. Select a cell.
2. Type the first line.
3. Press Alt + Enter.
4. Type the second line.
5. Press Enter to finish.

### Example

A single cell can contain:

```text
Ali Ahmed
Computer Science
Karachi
```

All three lines remain inside the same cell.

**Important Point:**

Use Wrap Text if necessary to display all lines properly within the cell.

---

## 15. Using the Formula Bar

The Formula Bar is located above the worksheet area.

It displays the contents of the currently selected cell.

Users can use it to:

- View cell contents.
- Edit text.
- Modify numbers.
- Edit formulas.
- Enter long expressions.

### Example

If cell A1 contains:

`Student Information`

Selecting A1 will display the same text in the Formula Bar.

If cell B2 contains:

```excel
=A2+B2
```

The Formula Bar displays the formula rather than only its calculated result.

---

## 16. Practical Classroom Activity

### Activity: Create and Edit Student Records

**Objective:** Practice entering, editing, copying, moving, finding and replacing data.

### Step 1: Create a New Workbook

Open Excel and create a blank workbook.

Save it as:

`Student_Data_Entry.xlsx`

### Step 2: Enter Student Information

Enter the following information:

| Roll No | Student Name | Class | City | Marks |
|---|---|---|---|---:|
| 101 | Ali | 10th | Karachi | 85 |
| 102 | Ahmed | 9th | Lahore | 78 |
| 103 | Sara | 10th | Islamabad | 92 |
| 104 | Usman | 9th | Multan | 75 |
| 105 | Ayesha | 10th | Karachi | 95 |

### Step 3: Edit Information

Perform the following tasks:

1. Change Ali's name to Ali Ahmed.
2. Change Ahmed's marks from 78 to 80.
3. Change Usman's city from Multan to Hyderabad.

### Step 4: Copy Information

1. Copy the Student Name column.
2. Paste it into another column.
3. Observe that the original information remains unchanged.

### Step 5: Move Information

1. Cut the Marks column.
2. Paste it into another location.
3. Observe that the original location is cleared after the move.

### Step 6: Find and Replace

1. Press Ctrl + F.
2. Search for Karachi.
3. Locate the matching cells.
4. Press Ctrl + H.
5. Replace Karachi with Peshawar.

### Step 7: Clear Contents

1. Select any cell containing sample information.
2. Press Delete.
3. Observe that the cell remains but its contents are removed.

### Step 8: Use Undo and Redo

1. Press Ctrl + Z.
2. Observe the previous action being reversed.
3. Press Ctrl + Y.
4. Observe the action being restored where supported.

### Step 9: Save the Workbook

Press Ctrl + S.

---

## 17. Important Keyboard Shortcuts

| Shortcut | Function |
|---|---|
| Enter | Confirm cell entry |
| Tab | Move to the next cell on the right |
| Shift + Tab | Move to the previous cell on the left |
| F2 | Edit active cell |
| Delete | Clear cell contents |
| Ctrl + C | Copy |
| Ctrl + X | Cut |
| Ctrl + V | Paste |
| Ctrl + Z | Undo |
| Ctrl + Y | Redo |
| Ctrl + F | Find |
| Ctrl + H | Find and Replace |
| Alt + Enter | Insert a new line within a cell |
| Ctrl + S | Save workbook |

---

## 18. Student Assessment

### Part A: Short Questions

1. What is data entry in Excel?
2. Name five types of data that can be entered into Excel.
3. How can you edit existing cell contents?
4. What is the purpose of the Formula Bar?
5. What is the difference between Clear Contents and Delete Cells?
6. What is the purpose of Undo?
7. What is the purpose of Redo?
8. What is Find and Replace?
9. What is the difference between Copy and Cut?
10. Which shortcut is used to enter multiple lines in a single cell?
11. How can you search for a particular student name?
12. What happens when you press Delete on a selected cell?

### Part B: Multiple Choice Questions

**Q1. Which shortcut is used to edit the active cell?**

A. F1  
B. F2  
C. F5  
D. F12

**Q2. Which shortcut is used to copy data?**

A. Ctrl + X  
B. Ctrl + V  
C. Ctrl + C  
D. Ctrl + Z

**Q3. Which shortcut is used to find information?**

A. Ctrl + F  
B. Ctrl + H  
C. Ctrl + S  
D. Ctrl + P

**Q4. Which shortcut is used to replace information?**

A. Ctrl + A  
B. Ctrl + H  
C. Ctrl + C  
D. Ctrl + N

**Q5. Which shortcut inserts a new line inside a cell?**

A. Ctrl + Enter  
B. Alt + Enter  
C. Shift + Enter  
D. Tab

**Q6. Which command reverses the previous action?**

A. Redo  
B. Save  
C. Undo  
D. Replace

**Q7. Which command removes cell contents without deleting the cell?**

A. Clear Contents  
B. Delete Sheet  
C. Delete Row  
D. Delete Column

**Q8. Which shortcut is used to move information?**

A. Ctrl + C  
B. Ctrl + X  
C. Ctrl + F  
D. Ctrl + Z

**Q9. Which key generally confirms data entry and moves down?**

A. Esc  
B. Enter  
C. Delete  
D. F1

**Q10. Which feature is used to search for existing information and replace it?**

A. AutoFill  
B. Find and Replace  
C. Sort  
D. Filter

---

## 19. Homework

### Theoretical Assignment

1. Define data entry.
2. Explain five types of data in Excel.
3. Explain three methods of editing cell contents.
4. Differentiate between Copy and Cut.
5. Explain Find and Replace.
6. Explain the difference between clearing contents and deleting cells.
7. Write ten useful keyboard shortcuts.

### Practical Assignment

Create a workbook named:

`Employee_Data.xlsx`

Enter the following information:

| Employee ID | Employee Name | Department | City | Salary |
|---|---|---|---|---:|
| 101 | Ali | IT | Karachi | 50000 |
| 102 | Ahmed | HR | Lahore | 45000 |
| 103 | Sara | Finance | Islamabad | 60000 |
| 104 | Usman | Marketing | Multan | 55000 |
| 105 | Ayesha | IT | Karachi | 65000 |

Perform these operations:

1. Enter all the employee information.
2. Edit Ali's name to Ali Ahmed.
3. Change Ahmed's salary to 48000.
4. Copy the Employee Name column to another location.
5. Move the Department column to another location.
6. Find the word Karachi.
7. Replace Karachi with Peshawar.
8. Clear the contents of one selected cell.
9. Use Undo and Redo.
10. Enter a three-line address in a single cell using Alt + Enter.
11. Save the workbook.

---

## 20. Lesson Summary

In this lesson, students learned:

- Entering text and numerical values.
- Entering dates and times.
- Understanding formula data.
- Editing existing cell contents.
- Using the Formula Bar.
- Clearing cell contents.
- Deleting cells.
- Using Undo and Redo.
- Finding specific information.
- Replacing existing information.
- Copying and moving data.
- Entering multiple lines within a cell.

### Key Takeaway

Accurate data entry and editing are essential Excel skills. Understanding these operations helps users maintain organized worksheets, correct mistakes and manage information efficiently.

---

**End of Lesson 05**
