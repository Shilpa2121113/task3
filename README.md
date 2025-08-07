#Task 1: Calculate Factorial Using a Function#


def factorial(n):
    result = 1
    for i in range(1, n + 1):
        result *= i
    return result 

num = int(input("Enter a number to calculate its factorial: "))
if num < 0:
    print("Factorial is not defined for negative numbers.")
else:
    print(f"The factorial of {num} is: {factorial(num)}")



#Task 2: Using the Math Module for Calculations#

import math
num = float(input("Enter a number: "))
sqrt_value = math.sqrt(num)
log_value = math.log(num)       
sine_value = math.sin(num)     
print(f"Square root of {num} is: {sqrt_value}")
print(f"Natural logarithm (ln) of {num} is: {log_value}")
print(f"Sine of {num} radians is: {sine_value}")


