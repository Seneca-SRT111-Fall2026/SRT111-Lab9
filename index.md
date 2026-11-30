<h1 align="center">SRT111 Lab 9 - Fall 2026</h1>

<p align="center">
<b>Prepared by:</b> Tiayyba Riaz<br>
<b>Total Marks:</b> 10<br>
<b>Percentage Towards Final Grade:</b> 2%
</p>

In Week 11 you ran `print(a + b)` with two `Fraction` objects and got `1`. But `a` and `b` are objects, not numbers, so how did `+` know what to do? The answer is **operator overloading**: when Python sees an operator, it calls a **special method** of the object. `a + b` runs `a.__add__(b)`, `a == b` runs `a.__eq__(b)`, and `print(a)` uses `a.__repr__()`. By writing these methods in your own class, you decide what `+`, `-`, `==` and `<` mean for your objects.

In the first part of this lab, you will **use** a `ComplexNumber` class that already has `__repr__` and `__add__`, then **add** `__sub__` and `__eq__` to it, and see the difference between `==`, `is` and `None`. In the second part, you will add operators to the `ItemRegister` class from Lab 8, **complete** a `Fraction` class that does exact fraction arithmetic, and write a short reflection on everything you have learned about classes.

As in Lab 8, every class lives in its own file (for example `complexnumber.py`), and you test it from a separate **tester** file (for example `task1.py`) that imports the class. Every tester has a `main()` function.

The lab is divided into two components:

- **Part A: In-Class Lab** (must be completed during the scheduled lab period and demonstrated to the professor for grading).
- **Part B: Take-Home Lab** (can be completed independently after the scheduled class and is submitted as a link to your GitHub repository).

## Academic Integrity and Use of AI

This lab is intended to assess your individual understanding of Python programming. You may use AI tools (e.g., ChatGPT, Copilot, Gemini) to help explain concepts, syntax, or error messages. However, all submitted code must be your own work, and you must be able to explain your solution if asked by the professor.

The reflection in Task 6 must be written in your own words. An AI-generated reflection will receive a grade of zero.

Submitting copied, shared, or AI-generated solutions as your own work may result in a grade of zero and may be handled according to the College Academic Integrity Policy.

## Lab Objectives

By the end of this lab, you should be able to:

- Explain what operator overloading means and why it makes code easier to read.
- Explain how Python turns an operator into a special method call (`a + b` runs `a.__add__(b)`).
- Write the special methods `__repr__`, `__add__`, `__sub__` and `__eq__` for your own class.
- Explain why `__add__` and `__sub__` return a **new** object instead of changing `self`.
- Explain the difference between `==` and `is`, and test for `None` with `is None`.
- Add comparison operators (`<`, `>`, `<=`, `>=`) to a class.
- Use a constructor with default values.
- Test a class by printing actual and expected results.

## Required Comment Header

For every `.py` file created in this lab (class files **and** tester files), include the following comment block at the top of the file. The starter code in this lab does **not** include it: add it yourself to every file, before the starter code. Marks are deducted for every missing header.

```python
# Author: Your Name
# Date: YYYY-MM-DD
# Purpose: Brief description of what the program does.
```

## Setting Up: One Folder for the Whole Lab

The tester files import the classes with lines such as `from complexnumber import ComplexNumber`. This works only when the class file and the tester file are in the **same folder** and you run the tester **from that folder**. For this reason, use **VS Code** for both parts of this lab (not Jupyter Lab), and keep **all** Lab 9 files in one folder.

- Open your local Git repository `SRT111F2026` on your computer.
- Create a new folder named `Lab09` inside the repository (capital `L`, then a zero: `Lab09`).
- Open the `Lab09` folder in VS Code. Create every file for Part A and Part B in this folder.
- Run each tester from the VS Code terminal, inside `Lab09`, for example: `python task1.py` (on a Mac, use `python3` if `python` is not found).

There are no starter files to download: copy the starter code for each task from this page.

<details markdown="1">

<summary><b>Common Errors in This Lab</b></summary>

<br>

| Error message | Most likely cause |
|---|---|
| `ModuleNotFoundError: No module named 'complexnumber'` | `complexnumber.py` is not in the same folder as the tester, or the terminal is not in the `Lab09` folder. Check the file name (all lower case). |
| `TypeError: unsupported operand type(s) for -: 'ComplexNumber' and 'ComplexNumber'` | The class has no `__sub__` method, or its name is misspelled. Special method names have **two** underscores before **and** after: `__sub__`. |
| `<__main__.ComplexNumber object at 0x...>` is printed | The class has no `__repr__` method, or its name is misspelled. |
| `TypeError: __repr__ returned non-string` | `__repr__` must return a string. Use `str()` around numbers before joining them with `+`. |
| `None` is printed | The method has no `return` statement (or still contains `pass`). |
| `c1 == c2` prints `False` for two objects with the same values | `__eq__` is missing or misspelled, so `==` only checks whether they are the same object. |
| `AttributeError: 'NoneType' object has no attribute ...` | The variable holds `None`, not an object. Test it with `if x is None:` before calling a method. |

</details>

---

## Part A - In-Class Lab [30% of Lab Marks]

Complete all assigned in-class tasks during your scheduled lab.

**Part A Marking (3 marks):**

| Task | Marks |
|---|---|
| Task 1 - Using Special Methods | 1.0 |
| Task 2 - Overloading Subtraction | 1.0 |
| Task 3 - Overloading Equality, and `is` vs `==` | 1.0 |
| **Total** | **3** |

- Complete Part A in VS Code, in your `Lab09` folder (see [Setting Up](#setting-up-one-folder-for-the-whole-lab)).
- Demonstrate your completed work to the professor before leaving the lab.
- The professor may ask you to explain portions of your code.
- No submission is required for Part A, but keep the files in `Lab09`: they are part of your final repository.

<details markdown="1">

<summary><b>Quick Reference: Operator Overloading and Special Methods</b></summary>

<br>

When Python sees an operator, it calls a **special method** of the object on the **left**:

| You write | Python runs | The method returns |
|---|---|---|
| `x + y` | `x.__add__(y)` | a new object |
| `x - y` | `x.__sub__(y)` | a new object |
| `x == y` | `x.__eq__(y)` | `True` or `False` |
| `x < y` | `x.__lt__(y)` | `True` or `False` |
| `x > y` | `x.__gt__(y)` | `True` or `False` |
| `print(x)`, `str(x)` | `x.__repr__()` | a string |
| `x = ClassName()` | `__init__` | (constructor) |

- Special method names start and end with **two underscores**. You already know one: `__init__`.
- Write the **operator** (`c1 + c2`), not the method name. Python calls the method for you.
- In `__add__(self, other)`, `self` is the object on the left of `+` and `other` is the object on the right. `other` is just a parameter name, like `price` in `addItem(self, price)`.
- Inside the class you may use `other._real`. The underscore rule is for code **outside** the class.
- `__repr__` **returns** a string. It does not print anything itself.

</details>

### Task 1 - Using Special Methods

**Objective:** Practice using a class that already has `__repr__` and `__add__`, and see how `print()` and `+` call them.

A **complex number** has a **real part** and an **imaginary part**, and is written like `3 + 4i`. To add two complex numbers, you add the real parts and add the imaginary parts: `(3 + 4i) + (1 + 2i) = 4 + 6i`. You do not need any more maths than this.

**Instructions:**

- Create a file named `complexnumber.py` and add the required comment header. Copy the following class into your file, below the comment header. This class is complete: do not change it, but read the comments carefully.

  ```python
  class ComplexNumber:
      # The constructor. ComplexNumber(3, 4) stands for 3 + 4i
      def __init__(self, real, imag):
          self._real = real
          self._imag = imag

      def getReal(self):
          return self._real

      def getImag(self):
          return self._imag

      # __repr__ returns the string that print() shows, for example "3 + 4i".
      # Without it, print() shows <__main__.ComplexNumber object at 0x...>
      def __repr__(self):
          return str(self._real) + " + " + str(self._imag) + "i"

      # __add__ runs when Python sees c1 + c2.
      # self is the object on the left of +, other is the object on the right.
      # It returns a NEW ComplexNumber, so c1 and c2 do not change.
      def __add__(self, other):
          newReal = self._real + other._real
          newImag = self._imag + other._imag
          return ComplexNumber(newReal, newImag)
  ```

- Create a file named `task1.py` (the **tester** for the `ComplexNumber` class) and add the required comment header. Copy the following starter code into your file, below the comment header:

  ```python
  from complexnumber import ComplexNumber


  def main():
      c1 = ComplexNumber(3, 4)        # done for you: creates 3 + 4i
      print("c1 =", c1)               # done for you: print() uses __repr__

      # 1. Create a second ComplexNumber for 1 + 2i, and store it in c2
      # 2. Print c2 the same way, starting with "c2 ="
      # 3. Add c1 and c2 with the + operator, and store the result in c3
      # 4. Print "c1 + c2 =" and c3
      # 5. Print c1 again, starting with "c1 =", to show that c1 did not change


  main()
  ```

- Complete `main()` by following the numbered comments.
- Run your script with `python task1.py` and verify the output.

**Expected Output:**

```text
c1 = 3 + 4i
c2 = 1 + 2i
c1 + c2 = 4 + 6i
c1 = 3 + 4i
```

> **Think about it:** When Python runs `c1 + c2`, which object is `self` and which is `other`? What would `print(c1)` show if you deleted the `__repr__` method?

### Task 2 - Overloading Subtraction

**Objective:** Practice writing a special method by following the example of `__add__`.

To subtract two complex numbers, subtract the real parts and subtract the imaginary parts: `(5 + 7i) - (2 + 3i) = 3 + 4i`.

**Instructions:**

- Open your `complexnumber.py` from Task 1. Copy the following method into the class, **below** `__add__` (keep the same indentation as the other methods):

  ```python
      def __sub__(self, other):
          # 1. Subtract the real part of other from the real part of self,
          #    and store the result in newReal
          # 2. Subtract the imaginary part of other from the imaginary part of self,
          #    and store the result in newImag
          # 3. Return a new ComplexNumber made from newReal and newImag
          # (Delete the word pass below when you add your code.)
          pass
  ```

- Complete `__sub__()` by following the numbered comments. Use `__add__()` as your example.
- Create a file named `task2.py` and add the required comment header. Copy the following starter code into your file, below the comment header:

  ```python
  from complexnumber import ComplexNumber


  def main():
      c1 = ComplexNumber(5, 7)        # done for you
      c2 = ComplexNumber(2, 3)        # done for you
      print("c1 =", c1)               # done for you
      print("c2 =", c2)               # done for you

      # 1. Subtract c2 from c1 with the - operator, store the result in c3,
      #    and print "c1 - c2 =" and c3
      # 2. Print "c1 + c2 - c2 =" and the result of c1 + c2 - c2
      #    (write the whole expression inside print())


  main()
  ```

- Complete `main()` by following the numbered comments.
- Run your script with `python task2.py` and verify the output.

**Expected Output:**

```text
c1 = 5 + 7i
c2 = 2 + 3i
c1 - c2 = 3 + 4i
c1 + c2 - c2 = 5 + 7i
```

> **Think about it:** `c1 + c2 - c2` uses two operators in one line. Python works left to right: which special method runs first, and what object does the second method receive as `self`?

<details markdown="1">

<summary><b>Quick Reference: == or is? And the None Reference</b></summary>

<br>

Without `__eq__`, `==` only checks whether two variables refer to the **same object**, so two objects with the same data are **not** equal:

```python
c1 = ComplexNumber(3, 4)
c2 = ComplexNumber(3, 4)
print(c1 == c2)        # False without __eq__: two different objects
```

`__eq__` makes `==` compare the **data**. It returns `True` or `False`:

| Code | Asks | Uses |
|---|---|---|
| `c1 == c2` | Do the two objects hold the **same data**? | your `__eq__` |
| `c1 is c2` | Are these two names for the **same object**? | (built in) |
| `c1 != c2` | The opposite of `==` | Python uses your `__eq__` and flips the answer |

`c4 = c1` does **not** make a new object. It gives the same object a second name (Week 11: object references).

**`None`** means "no object". A variable can hold `None` before an object exists. Calling a method on `None` causes an error, so test it with `is None` first:

```python
answer = None
if answer is None:
    print("No answer yet")
else:
    print(answer)
```

</details>

### Task 3 - Overloading Equality, and `is` vs `==`

**Objective:** Practice writing `__eq__`, and see the difference between `==`, `is` and `None`.

**Instructions:**

- Open your `complexnumber.py`. Copy the following method into the class, **below** `__sub__`:

  ```python
      def __eq__(self, other):
          # 1. Check if the real part of self equals the real part of other,
          #    and store the answer (True or False) in sameReal
          # 2. Check if the imaginary parts are equal, and store the answer in sameImag
          # 3. Return True only if both sameReal and sameImag are True (use and)
          # (Delete the word pass below when you add your code.)
          pass
  ```

- Complete `__eq__()` by following the numbered comments.
- Create a file named `task3.py` and add the required comment header. Copy the following starter code into your file, below the comment header:

  ```python
  from complexnumber import ComplexNumber


  def main():
      c1 = ComplexNumber(3, 4)                # done for you
      c2 = ComplexNumber(3, 4)                # done for you: same data as c1
      c3 = ComplexNumber(2, 5)                # done for you
      c4 = c1                                 # done for you: no new object is made!

      print("c1 == c2:", c1 == c2)            # done for you
      # 1. Print "c1 == c3:" and the result of c1 == c3
      # 2. Print "c1 is c2:" and the result of c1 is c2
      # 3. Print "c1 is c4:" and the result of c1 is c4
      # 4. Print "c1 != c3:" and the result of c1 != c3

      print()                                 # done for you
      print("--- None ---")                   # done for you
      answer = None                           # done for you: no object yet
      # 5. If answer is None, print "No answer yet". Otherwise, print answer
      # 6. Store c1 + c3 in answer, then write the same if/else from step 5 again


  main()
  ```

- Complete `main()` by following the numbered comments. Use `is None`, not `== None`.
- Run your script with `python task3.py` and verify the output.

**Expected Output:**

```text
c1 == c2: True
c1 == c3: False
c1 is c2: False
c1 is c4: True
c1 != c3: True

--- None ---
No answer yet
5 + 9i
```

> **Think about it:** You never wrote a `__ne__` method, but `c1 != c3` still works. Where does its answer come from? And why does `c1 == c2` print `True` while `c1 is c2` prints `False`?

---

## Part B - Take-Home Lab [70% of Lab Marks]

Complete the following tasks independently after the scheduled lab using VS Code, in the same `Lab09` folder as Part A.

**Part B Marking (7 marks):**

| Task | Marks |
|---|---|
| Task 4 - Adding Operators to ItemRegister | 2.0 |
| Task 5 - Completing the Fraction Class | 3.0 |
| Task 6 - Reflection | 2.0 |
| Submission requirements (exact repo, folder and file names, comment headers, code pushed to GitHub) | up to 100% deduction may apply |
| **Total** | **7** |

> Marks are awarded only when the required classes, methods and operators are used as instructed. Correct output alone is not enough.

**Before You Begin:**

- Make sure your Part A files are in `SRT111F2026/Lab09`.
- Use these file names **exactly**, all in lower case: `itemregister.py`, `task4.py`, `fraction.py`, `task5.py`, `reflection.txt`.

**For each task:**

- Run the tester from the `Lab09` folder using the VS Code terminal and compare your output with the expected output.
- `task4.py` and `task5.py` ask you to answer a question in a **comment** at the bottom of the file. These answers are marked, so do not skip them.
- No screenshots or PDF are required for this lab. Your code in GitHub is your submission.

### Task 4 - Adding Operators to ItemRegister

**Objective:** Practice adding `__repr__`, `__add__` and a comparison operator to a class you already know.

In Lab 8, Task 6, you completed `ItemRegister`, which stores every item as a `(name, price)` tuple in a list. A café uses one `ItemRegister` for the morning and one for the evening. At closing time, the manager wants to **print** each register, **add** the two registers together to see the whole day, and use `>` to see which shift collected more money.

**Instructions:**

- Create a file named `itemregister.py` in `Lab09` and add the required comment header. Copy the following starter code into your file, below the comment header. The first four methods are done for you (they are the same as in Lab 8):

  ```python
  class ItemRegister:
      def __init__(self):
          self._items = []                        # done for you: a list of (name, price) tuples

      def addItem(self, name, price):
          self._items.append((name, price))       # done for you

      def getCount(self):
          return len(self._items)                 # done for you

      def getTotal(self):
          total = 0.0                             # done for you
          for name, price in self._items:
              total = total + price
          return total

      def __repr__(self):
          # 1. Return a string like:   ItemRegister: 2 items, total 5.75
          #    Use self.getCount() and self.getTotal(), and show the total with 2 decimals:
          #    return f"ItemRegister: {self.getCount()} items, total {self.getTotal():.2f}"
          # (Delete the word pass below when you add your code.)
          pass

      def __add__(self, other):
          # 2. Create a new ItemRegister object and store it in result
          # 3. Set result._items to self._items + other._items
          #    (+ on two lists joins them into one new list)
          # 4. Return result
          # (Delete the word pass below when you add your code.)
          pass

      def __gt__(self, other):
          # 5. Return True if the total of self is greater than the total of other
          #    (compare self.getTotal() and other.getTotal() with >)
          # (Delete the word pass below when you add your code.)
          pass
  ```

- Complete `__repr__()`, `__add__()` and `__gt__()` by following the numbered comments. `__add__()` must return a **new** `ItemRegister`: it must not change `self` or `other`.
- Create a file named `task4.py` and add the required comment header. Copy the following starter code into your file, below the comment header:

  ```python
  from itemregister import ItemRegister


  def main():
      morning = ItemRegister()                    # done for you
      morning.addItem("Coffee", 2.50)
      morning.addItem("Muffin", 3.25)

      evening = ItemRegister()                    # done for you
      evening.addItem("Tea", 2.00)
      # 1. Add one more item to evening: "Sandwich" for 7.50

      # 2. Print morning, and then print evening (print() uses __repr__)
      # 3. Add the two registers with the + operator, store the result in day,
      #    and print "Whole day:" and day
      # 4. Use the > operator with if/else to print one of:
      #    "Morning collected more money"
      #    "Evening collected more money"
      # 5. Print morning again, to show that + did not change it


  main()

  # Reflection (answer in 2-4 sentences):
  # In Lab 8, print(register1) showed <itemregister.ItemRegister object at 0x...>. What changed in this lab?
  # When Python runs morning + evening, which object is self and which is other,
  # and why does morning not change?
  ```

- Complete `main()` by following the numbered comments. Do not change the code that is done for you.
- At the **bottom** of `task4.py`, answer the reflection question in a comment of 2-4 sentences.
- Run your script with `python task4.py` and verify the output.

**Expected Output:**

```text
ItemRegister: 2 items, total 5.75
ItemRegister: 2 items, total 9.50
Whole day: ItemRegister: 4 items, total 15.25
Evening collected more money
ItemRegister: 2 items, total 5.75
```

> **Think about it:** In Lab 8, Task 4, you compared two registers with `if register1.getTotal() > register2.getTotal():`. Compare that line with `if morning > evening:`. Which one is easier to read?

<details markdown="1">

<summary><b>Quick Reference: How the Fraction Class Works</b></summary>

<br>

A fraction such as `3/4` has a **numerator** (top number, `3`) and a **denominator** (bottom number, `4`). In the class, they are stored in `self._numerator` and `self._denominator`. For the other fraction, use `other._numerator` and `other._denominator`.

**The constructor has default values.** If you leave out an argument, it uses the value after the `=` sign:

| Code | Fraction created |
|---|---|
| `Fraction()` | `0/1` (both defaults) |
| `Fraction(5)` | `5/1` (default denominator) |
| `Fraction(3, 4)` | `3/4` |
| `Fraction(2, 4)` | `1/2` (always stored in smallest form) |

**The formulas** (`a/b` is `self`, `c/d` is `other`):

| Operation | Formula | In Python |
|---|---|---|
| Add | `(a*d + b*c) / (b*d)` | `__add__` (done for you) |
| Subtract | `(a*d - b*c) / (b*d)` | `__sub__` (you write it) |
| Less than | `a*d < b*c` | `__lt__` (done for you) |
| Greater than | `a*d > b*c` | `__gt__` (you write it) |
| Less than or equal | `a*d <= b*c` | `__le__` (you write it) |
| Greater than or equal | `a*d >= b*c` | `__ge__` (you write it) |

For the comparisons, keep the two sides of `__lt__` exactly the same and change **only** the operator.

</details>

### Task 5 - Completing the Fraction Class

**Objective:** Practice writing several special methods by following examples, and test every operator of a class.

In Week 11 you used Python's `Fraction` class (`from fractions import Fraction`). In this task, you will complete **your own** `Fraction` class that works the same way. It stores fractions exactly, instead of turning them into decimals that can lose precision (try `print(0.1 + 0.2)` to see why that matters).

**Instructions:**

- Create a file named `fraction.py` and add the required comment header. Copy the following starter code into your file, below the comment header. The constructor and the methods marked "done for you" are complete: read them, but do not change them.

  ```python
  import math


  class Fraction:
      # Done for you: the constructor. It has default values, so Fraction() is 0/1.
      # It stores every fraction in its smallest form (2/4 is stored as 1/2),
      # and keeps the minus sign on the numerator.
      def __init__(self, numerator=0, denominator=1):
          if denominator == 0:
              raise ZeroDivisionError("Denominator cannot be zero.")
          if denominator < 0:                     # move the minus sign to the top
              numerator = -numerator
              denominator = -denominator
          divisor = math.gcd(numerator, denominator)   # largest number that divides both
          self._numerator = numerator // divisor
          self._denominator = denominator // divisor

      def __repr__(self):
          # done for you: print() shows a fraction like 3/4
          return str(self._numerator) + "/" + str(self._denominator)

      def __add__(self, other):
          # done for you: a/b + c/d = (a*d + b*c) / (b*d)
          num = self._numerator * other._denominator + self._denominator * other._numerator
          den = self._denominator * other._denominator
          return Fraction(num, den)

      def __sub__(self, other):
          # a/b - c/d = (a*d - b*c) / (b*d)
          # 1. Work out num by following __add__, but with - in the middle
          # 2. Work out den, the same way as in __add__
          # 3. Return a new Fraction made from num and den
          # (Delete the word pass below when you add your code.)
          pass

      def __eq__(self, other):
          # done for you: equal if the numerators are equal and the denominators are equal
          sameTop = self._numerator == other._numerator
          sameBottom = self._denominator == other._denominator
          return sameTop and sameBottom

      def __lt__(self, other):
          # done for you: a/b < c/d is the same as a*d < b*c
          return self._numerator * other._denominator < self._denominator * other._numerator

      def __gt__(self, other):
          # 4. Return True if self is greater than other.
          #    Copy the return line of __lt__ and change < to >
          # (Delete the word pass below when you add your code.)
          pass

      def __le__(self, other):
          # 5. Return True if self is less than or equal to other (use <=)
          # (Delete the word pass below when you add your code.)
          pass

      def __ge__(self, other):
          # 6. Return True if self is greater than or equal to other (use >=)
          # (Delete the word pass below when you add your code.)
          pass
  ```

- Complete `__sub__()`, `__gt__()`, `__le__()` and `__ge__()` by following the numbered comments.
- Create a file named `task5.py` and add the required comment header. Copy the following starter code into your file, below the comment header:

  ```python
  from fraction import Fraction


  def main():
      f1 = Fraction(1, 2)                         # done for you
      f2 = Fraction(3, 4)                         # done for you
      print("f1 =", f1)                           # done for you
      print("f2 =", f2)                           # done for you
      print("f1 + f2 =", f1 + f2)                 # done for you
      print("f1 < f2:", f1 < f2)                  # done for you

      # 1. Print "f1 - f2 =" and the result of f1 - f2
      # 2. Print the results of f1 > f2, f1 <= f2 and f1 >= f2, one per line,
      #    in the same style as "f1 < f2:" above
      # 3. Print "Fraction(2, 4) == f1:" and the result of Fraction(2, 4) == f1
      # 4. Create a Fraction with the default values (no arguments), store it in f3,
      #    and print "f3 =" and f3
      # 5. Print "f1 - f1 == f3:" and the result of f1 - f1 == f3


  main()

  # Reflection (answer in 2-4 sentences):
  # Fraction(2, 4) and Fraction(1, 2) were created with different numbers, but == says
  # they are equal. Which part of the class makes this work? Why does __eq__ need
  # the constructor to store every fraction in its smallest form?
  ```

- Complete `main()` by following the numbered comments.
- At the **bottom** of `task5.py`, answer the reflection question in a comment of 2-4 sentences.
- Run your script with `python task5.py` and verify the output.

**Expected Output:**

```text
f1 = 1/2
f2 = 3/4
f1 + f2 = 5/4
f1 < f2: True
f1 - f2 = -1/4
f1 > f2: False
f1 <= f2: True
f1 >= f2: False
Fraction(2, 4) == f1: True
f3 = 0/1
f1 - f1 == f3: True
```

> **Think about it:** Replace `f2` with `Fraction(1, 2)` and run the script again. Which comparisons change? Is that what you expected for two equal fractions? Change it back before you submit.

### Task 6 - Reflection

**Objective:** Reflect on what you have learned about object-oriented programming in Weeks 10 to 12.

**Instructions:**

- Create a text file named `reflection.txt` in `Lab09`. On the first two lines, write your name and the date. (This is a text file, so it does not need the `#` comment header.)
- Below that, write a reflection of **150 to 250 words**, in your own words, in which you:
  - Explain these concepts: **class**, **object**, **instance variable**, **method**, **encapsulation** and **operator overloading**.
  - Describe how they connect. For example: how the constructor creates instance variables, or how operator overloading is just a special method written inside a class.
  - Share your own thoughts: which concept you found most interesting or most challenging, and how these topics changed the way you see Python programming.
- Use examples from your own code in Labs 8 and 9 (for example, `CashRegister`, `ItemRegister` or `ComplexNumber`).

> **Reminder:** The reflection must be your own writing. An AI-generated reflection will receive a grade of zero.

## Part B Submission

Part B is graded **directly from your GitHub repository**. The structure below must match **exactly**, including upper and lower case. A file with the wrong name or in the wrong folder is treated as missing.

```text
SRT111F2026/                   <- your repository, with exactly this name
└── Lab09/                     <- capital L, zero, nine
    ├── complexnumber.py       <- Part A, Tasks 1 to 3 (with __sub__ and __eq__)
    ├── task1.py               <- Part A, Task 1
    ├── task2.py               <- Part A, Task 2
    ├── task3.py               <- Part A, Task 3
    ├── itemregister.py        <- Task 4
    ├── task4.py               <- Task 4
    ├── fraction.py            <- Task 5
    ├── task5.py               <- Task 5
    └── reflection.txt         <- Task 6
```

- Do **not** rename the repository, and do not put the files in a sub-folder of `Lab09` or at the top level of the repository.
- Push **all** nine files. Part A files are graded in class and do not change your Part B grade, but they must be in your repository.
- Commit and push the `Lab09` folder to GitHub. Open your repository on github.com in a browser and confirm that all nine files are inside `Lab09`.
- On Blackboard, submit **only the link** to your repository, for example: `https://github.com/yourgithubusername/SRT111F2026`
- No screenshots and no PDF are required.

### Part B Grading Checklist

Your repository will be checked against the following list. Use it to check your own work before you submit.

| # | Check |
|---|---|
| 1 | The repository is named `SRT111F2026` and contains a folder named `Lab09`. |
| 2 | `Lab09` contains the nine files with the exact names shown above. |
| 3 | Every `.py` file starts with the required comment header (Author, Date, Purpose), and `reflection.txt` starts with your name and the date. |
| 4 | Every tester (`task4.py` and `task5.py`) has a `main()` function, calls `main()`, runs from the `Lab09` folder without errors and prints the expected output. |
| 5 | Task 4: `__repr__` returns the string (it does not print it), `__add__` returns a **new** `ItemRegister` without changing `self` or `other`, and `__gt__` compares the totals. `task4.py` uses `print()`, `+` and `>` on the registers (not the method names) and has the reflection comment at the bottom. |
| 6 | Task 5: `__sub__`, `__gt__`, `__le__` and `__ge__` are completed by following the given examples, and `task5.py` uses the operators (`-`, `>`, `<=`, `>=`, `==`) and creates `f3` with the default values. `task5.py` has the reflection comment at the bottom. |
| 7 | Task 6: `reflection.txt` is 150 to 250 words, explains all six concepts in your own words, and gives your own thoughts. |
| 8 | The repository link was submitted on Blackboard. |

> **Deductions:** Marks are deducted for **every** missing comment header (Author, Date, Purpose), incorrect file or folder name, file in the wrong place, and missing reflection comment. Serious problems, such as a repository that cannot be found or code that was not pushed, can lead to a deduction of up to 100% of Part B.
