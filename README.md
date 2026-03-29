# Lab 9: Operator Overloading
**Weight:** 2% <br>
**Work Type:** Individual <br>
Environment: GitHub Codespaces<br>
**Submission Format:** Screenshots

----

## Introduction
Imagine being able to add two objects using `+` just like numbers — this is what operator overloading allows you to do. In this lab, you will explore operator overloading in Python using special (dunder) methods. These methods allow objects of your custom classes to behave like built-in data types when using operators such as `+`, `-`, and `==`.

You will begin by implementing a ComplexNumber class and gradually enhance it by overloading operators like addition, subtraction, and equality. This will help you understand how Python internally maps operators to special methods such as `__add__()`, `__sub__()`, and `__eq__()`.

Next, you will apply these concepts to a Fraction class to perform precise arithmetic operations without relying on floating-point numbers.

By the end of this lab, you will have a stronger understanding of:

- How operator overloading works in Python
- How special methods enable intuitive object behavior
- How object-oriented programming improves code readability and usability

You will also complete a short reflection to consolidate your understanding of these concepts.

----

### Lab Objectives
By the end of this lab, you will be able to:
- Implement operator overloading in Python using special methods such as `__add__()`, `__sub__()`, and `__eq__()`
- Apply special methods to enable custom objects to work with built-in operators like `+`, `-`, and `==`
- Design and test Python classes that model real-world concepts (e.g., complex numbers and fractions)
- Analyze how operator overloading improves code readability and usability
- Design and test Python classes using multiple operator overloads and validate their behavior through program output
- Reflect on how object-oriented programming principles were applied in this lab

---

# Submission Instructions
For each task, complete the following steps:
1. Write the script in Codespaces.  
2. Run the script from the **terminal**.  
3. Take a screenshot that clearly shows:  
   - Your **code** in the editor.  
   - The **terminal output**
   - Your **username** visible in the terminal
4. Insert each screenshot into a Word document under the appropriate heading:
   - Example: **Task 1**, **Task 2**, **Task 3**, etc.
   - If a task requires multiple screenshots, ensure they are placed in the correct order
   - Upto 30% marks will eb deducted if the screenshots are not correctly organized under appropiate headings
6. After completing all tasks, convert the Word document to PDF.  Name the PDF file using your `yoursenecausername.pdf`
7. Submit the PDF file as your final lab submission on Blackbaord.

----

## INVESTIGATION 1: CREATING A COMPLEX NUMBERS CLASS AND OVERLOADING OPERATORS 
In this investigation, you will learn how to represent complex numbers in Python and how to use operator overloading to work with them. We are using the example of complex numbers becasue the operator overloading makes so much sense for complex numbers.

A **complex number** consists of two parts:
- A **real part**
- An **imaginary part**

It is typically written in the form:
```code
a + bi
```
Where:
- `a` is the real part  
- `b` is the imaginary part  
- `i` is the imaginary unit, where i² = -1  
For exmaple:
```code
3 + 4i
```
This means:

- Real part = 3
- Imaginary part = 4

### Why Use a Class?
Instead of storing the real and imaginary parts in separate variables, we can create a class to represent a complex number as a single object.
This allows us to:
- Group related data (real and imaginary parts)
- Add functionality (such as addition and subtraction)
- Make our code cleaner and easier to use
  
```python
class ComplexNumber:
    def __init__(self, real, imag):
        self._real = real
        self._imag = imag

    def display(self):
        print(f"{self._real} + {self._imag}i")


# Example usage
c1 = ComplexNumber(18, 2)
c1.display()  # Output: 18 + 2i

c2 = ComplexNumber(3, 7)
c2.display()  # Output: 3 + 7i
```
### Adding two Complext Number by Overloading + Operator

To add two complex numbers, we add their **real parts** and **imaginary parts** separately.

Example: 
```code
(3 + 4i) + (1 + 2i) = (3 + 1) + (4i + 2i) = 4 + 6i
```
In Python, we can overload the `+ `operator by implementing a special method called:
```python
__add__(self, other)
```
- self → the object on the left side of +
- other → the object on the right side of +

```Python
class ComplexNumber:
    def __init__(self, real, imag):
        self._real = real
        self._imag = imag

    def display(self):
        print(f"{self._real} + {self._imag}i")

    def __add__(self, other):
        new_real = self._real + other._real
        new_imag = self._imag + other._imag
        return ComplexNumber(new_real, new_imag)

# Example usage
c1 = ComplexNumber(18, 2)
c2 = ComplexNumber(3, 7)
c3 = c1 + c2 # __add__() method is called when this statement executes. c1 is passed to `self` reference and c2 is passed to `other` reference
c3.display()
```
#### What Happens Behind the Scenes?

When you write:
```python
c3 = c1 + c2
```
Python automatically converts this to:
```python
c3 = c1.__add__(c2)
```
This is what allows custom objects to work with operators like +.

### Overloading `__Str__` to Print the Class Objects

So far, we have been using a custom `display()` method to print our complex numbers.
Wouldn't it be more convenient if we could simply use the built-in `print()` function?
Python allows us to do this by implementing a special method called:
```python
__str__(self)
```
The `__str__()` method defines how an object is converted to a string when:

- `print()` is called
- `str()` is used
  
```Python
class ComplexNumber:
    def __init__(self, real, imag):
        self._real = real
        self._imag = imag

    def __add__(self, other):
        new_real = self._real + other._real
        new_imag = self._imag + other._imag
        return ComplexNumber(new_real, new_imag)

    def __str__(self):
        return(f"{self._real} + {self._imag}i")


# Example usage
c1 = ComplexNumber(1, 2)
print(c1) # output: 1 + 2i
  
c2 = ComplexNumber(3, 4)
print(c2) # output: 3 + 4i

c3 = c1 + c2
print(c3) #4 + 6i

```
#### What Happens Behind the Scenes?
When you write:
```python
print(c1)
```
Python internally calls:
```python
str(c1)   →   c1.__str__()
```
We have used two special methods so far: `__add__()` and  `__str__()`.
Now it is your turn.

### Task 1 - Overload the subtraction operator
**Objective:** Learn how to overload the subtraction operator in Python by implementing the __sub__() special method in a custom class.

**Instructions:**
- Create a new Python file called `complexnumber.py`.
- Copy the code from above class `ComplexNumber` in the file.
- Create a new method called `__sub__(self, other)` inside the class. This method should:
  - take two objects of the class and subtract them.
  - return a new ComplexNumber object whose real and imaginary parts are the difference of the two operands.
  - this is the same as the implementation of `__add__()`. Just subtract instead of addition.
- Create a new file called `complexnumber_tester.py`.
- Import the `ComplexNumber` class and write a `main()` function that:
  - Creates two complex number objects.
  - Subtracts them using the `-` operator.
  - Displays the result using your class’s __str__() method.
- Run the script from command line using the command: Python `./complexnumbers_tester.py`.
- Take a clear screenshot showing:
   - The __sub__() method in `complexnumber.py`.
  - The new __sub__() test code in `main()`.
  - The terminal output.
  
### Task 2 - Overload the Equality Operator (__eq__)
**Objective:** Learn how to overload the equality operator `(==)` in Python to compare two objects based on their attribute values..

**Instructions:**
- Open your existing `complexnumber.py` file.
- Add a new method called `__eq__(self, other)` inside the `ComplexNumber` class.
- This method should:
  - Compare the real parts and imaginary parts of both objects
  - return True if both the real and imaginary parts of the two complex numbers are equal, and False otherwise.
- Inside the `main()` function, add code to test the equality operator.
  ```
  def main():
    c1 = ComplexNumber(3, 4)
    c2 = ComplexNumber(3, 4)
    c3 = ComplexNumber(2, 5)

    print("c1 == c2:", c1 == c2)  # Expected: True
    print("c1 == c3:", c1 == c3)  # Expected: False

  ```
- Run your script from the command line:
- Take a screenshot showing:
  - The __eq__() method in `complexnumber.py`.
  - The new equality test code in `main()`.
  - The terminal output.

## INVESTIGATION 2: UNDERSTANDING AND USING THE GIVEN FRACTION CLASS.
In this lab, you are provided with a Fraction class that demonstrates how Python’s special methods can be used to overload basic mathematical operators.
The purpose of this class is to represent and manipulate fractions as exact rational numbers, rather than converting them to decimal values that can lose precision.

Some of the special methods in the Fraction class have already been implemented for you. Your task is to carefully study the completed methods to understand how operator overloading works and then complete the remaining methods according to the given comments.

### Task 3 - Complete the methods in fraction class
**Objective:** Strengthen your understanding of operator overloading by completing missing special methods in a Fraction class that supports arithmetic and comparison operations.

**Instructions:**
- Open the provided file `fraction.py.`
- This file contains a partially completed `Fraction` class that uses Python’s special methods to overload basic math and comparison operations (such as addition, subtraction, multiplication, etc.).
- Carefully read the methods that are already implemented. Understand how they work before modifying or adding new ones.
- Complete the remaining methods as directed by the comments in the `fraction.py` file.
   - (Each incomplete method will have a comment explaining what needs to be done.)
- Create a new file called `fraction_tester.py`.
- Import `fraction` class in your tester file.
- Write a  `main()` that:
   - Creates two Fraction objects (e.g., f1 = Fraction(1, 2) and f2 = Fraction(3, 4))
   - Demonstrates the use of all methods from the Fraction class, including those you completed.
- Take clear screenshots showing:
   - The methods you completed in fraction.py
   - The test code in fraction_tester.py
   - The output in the terminal
   - Label and organize your screenshots properly.


## INVESTIGATION 4: REFLECTION
Over the past three weeks, we have covered several key concepts in Python, including classes, objects, encapsulation, instance variables, calling methods, and operator overloading. Reflect on what you have learned so far and explain your understanding of each of these concepts. Additionally, share your thoughts on how you feel about these topics and how they have impacted your interest in Python programming.

### Task 4 - Reflection and Summary
**Objective:** Reflect on the key Python concepts you have learned over the past three weeks and explain how they have contributed to your understanding of object-oriented programming.

**Instructions:**
- Write a short reflection (about 150–250 words) in which you:
   - Explain your understanding of each of these concepts in your own words.
   - Describe how they connect to one another (for example, how objects use instance variables or how operator overloading fits into classes).
   - Share your personal thoughts on learning these topics — for instance, which concepts you found most interesting or challenging, and how they have influenced your view of Python programming.
- This reflection must be submitted as part of your Lab 9 work.
- You may write it directly in a text or Word document and include it in your lab report PDF. This should be your own reflection, AI generated responses will be graded as zero.
- 
## Lab 9 Sign-Off
- Submit a PDF on Blackboard, named using your Seneca username (e.g., **yoursenecausername.pdf**).
- The PDF must include screenshots of the following scripts and their terminal output, clearly showing your GitHub username.
    - Task 1
    - Task 2
    - Task 3
    - Task 4
     
- Ensure the code and output are clearly readable. Screenshots should be high-resolution (minimum 800x600) and not blurry.
- Blurry or unreadable submissions will be returned for redo. Resubmissions will only be graded as **Satisfactory** with a grade of 0, provided the work is satisfactory.




