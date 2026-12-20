# 🧮 Datatypes-Complex Number Creation in Python

## AIM
To write a Python program that reads two integers, creates a complex number using them, and prints the complex number along with its real and imaginary parts.

## ALGORITHM
1. Read an integer from the user and store it in variable a.
2. Read another integer and store it in variable b.
3. Create a complex number x using complex(a, b).
4. Print the complex number x.
5. Print the real part using x.real.
6. Print the imaginary part using x.imag.

## PROGRAM
```python
a = int(input("Enter real part: "))
b = int(input("Enter imaginary part: "))

x = complex(a, b)

print("Complex number:", x)
print("Real part:", x.real)
print("Imaginary part:", x.imag)
```

## OUTPUT
```text
Enter real part: 5
Enter imaginary part: 3
Complex number: (5+3j)
Real part: 5.0
Imaginary part: 3.0
```

## RESULT
Thus, the Python program to create a complex number and print its real and imaginary parts was successfully executed.
