**AIM:**
To study and implement conditional statements in Python using `if`, `if-else`, and `if-elif-else` constructs to solve various decision-making problems.

---

**THEORY:**
Conditional statements in Python enable a program to make decisions based on specific conditions. The `if` statement executes a block of code when a given condition evaluates to true. The `else` statement executes when the condition is false, while the `elif` statement allows checking multiple conditions sequentially.

These statements are commonly used with relational operators (`>`, `<`, `==`, `>=`, `<=`) and logical operators (`and`, `or`, `not`) to perform comparisons and control the program flow. Conditional statements are widely applied in real-world scenarios such as grading systems, number classification, eligibility checking, salary calculations, tax computation, and other decision-based logic. They form the foundation of problem-solving and logical reasoning in Python programming.

---

### ALGORITHM 1: Check Whether a Number is Positive, Negative, or Zero

1. Start
2. Input a number from the user.
3. If the number is greater than zero, display “Positive number”.
4. Else if the number is equal to zero, display “Zero”.
5. Else, display “Negative number”.
6. Stop

---

### ALGORITHM 2: Check Whether a Number is Even or Odd

1. Start
2. Input a number from the user.
3. Find the remainder when the number is divided by 2.
4. If the remainder is equal to 1, display “Odd number”.
5. Else, display “Even number”.
6. Stop

---

### ALGORITHM 3: Find the Largest of Three Numbers

1. Start
2. Input three numbers from the user.
3. If the first number is greater than or equal to the other two, select it as the largest.
4. Else if the second number is greater than or equal to the other two, select it as the largest.
5. Else, select the third number as the largest.
6. Display the largest number.
7. Stop

---

### ALGORITHM 4: Display Grade Based on Marks

1. Start
2. Input marks from the user.
3. If marks ≥ 90, display “Grade A”.
4. Else if marks ≥ 75 and < 90, display “Grade B”.
5. Else if marks ≥ 60 and < 75, display “Grade C”.
6. Else if marks ≥ 40 and < 60, display “Grade D”.
7. Else, display “Failed”.
8. Stop

---

### ALGORITHM 5: Check Whether a Year is a Leap Year

1. Start
2. Input a year from the user.
3. If the year is divisible by 400, it is a leap year.
4. Else if the year is divisible by 4 and not divisible by 100, it is a leap year.
5. Else, it is not a leap year.
6. Display the result.
7. Stop

---

### ALGORITHM 6: Check Whether Characters are Vowels or Consonants

1. Start
2. Input a word from the user.
3. Read each character of the word one by one.
4. Check if the character is in the set of vowels (a, e, i, o, u in both cases).
5. If true, display that the character is a vowel.
6. Else, display that the character is a consonant.
7. Repeat for all characters in the word.
8. Stop

---

### ALGORITHM 7: Calculate the Gross Salary of an Employee

1. Start
2. Input the basic salary of the employee.
3. If basic salary ≤ 10000:

   * HRA = 20% of basic salary
   * DA = 80% of basic salary
4. Else if basic salary ≤ 20000:

   * HRA = 25% of basic salary
   * DA = 90% of basic salary
5. Else:

   * HRA = 30% of basic salary
   * DA = 95% of basic salary
6. Calculate gross salary = basic salary + HRA + DA.
7. Display the gross salary.
8. Stop

---

### ALGORITHM 8: Calculate Annual Income Tax Based on Income

1. Start
2. Input the taxable annual income.
3. If income ≤ 250000, tax = 0.
4. Else if income ≤ 500000, tax = 5% of (income − 250000).
5. Else if income ≤ 1000000,
   tax = 20% of (income − 500000) + tax for previous slab.
6. Else,
   tax = 30% of (income − 1000000) + tax for previous slabs.
7. Display the net tax.
8. Stop

---

### ALGORITHM 9: Date Increment Using Split Function

1. Start
2. Input a date in the format DD/MM/YYYY.
3. Split the date using “/” as a separator.
4. Convert day, month, and year into integers.
5. Create a list containing the number of days in each month.
6. Check whether the entered month is valid.
7. If the month is February and the year is a leap year, set February days to 29.
8. Check whether the entered day is valid for the given month.
9. If the day is less than the maximum days of the month, increment the day by 1.
10. Else, set day to 1 and increment the month.
11. If the month exceeds 12, reset month to 1 and increment the year.
12. Display the incremented date.
13. Stop

---

**CONCLUSION:**
Thus, we successfully studied and implemented Python conditional statements using `if`, `elif`, and `else` constructs. The programs demonstrated decision-making for tasks such as number classification, finding the largest value, grading systems, leap year checking, vowel and consonant identification, salary calculation, income tax computation, and date increment. These examples provided a clear understanding of how conditional logic is applied to solve real-world problems effectively in Python.
# exp6
