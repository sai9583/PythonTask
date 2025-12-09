# PythonTask 1:

# Python Operators – Notes, Examples & Output

#Arithmetic Operators

#Arithmetic operators are used to perform basic mathematical operations.

#Operator | Meaning             

# +        | Addition            
# -        | Subtraction        
# *        | Multiplication      
# /        | Division            
# %        | Modulus (remainder) 
# **       | Exponent (power)    
# //       | Floor division      

#Example Program
#python

a= 10
b = 3

print("a + b =", a + b)
print("a - b =", a - b)
print("a * b =", a * b)
print("a / b =", a / b)
print("a % b =", a % b)
print("a ** b =", a ** b)
print("a // b =", a // b)

#Output
#a + b = 13
#a - b = 7
#a * b = 30
#a / b = 3.3333333333333335
#a % b = 1
#a ** b = 1000
#a // b = 3

# Relational / Comparison Operators

#Used to compare two values. Result is True or False.

# Operator | Meaning                  

# ==       | Equal to                 
# !=       | Not equal to             
# >        | Greater than             
# <        | Less than                
# >=       | Greater than or equal to 
# <=       | Less than or equal to    

#Example Program

#python

a = 10
b = 20

print(a == b)
print(a != b)
print(a > b)
print(a < b)
print(a >= b)
print(a <= b)

#Output

#False
#True
#False
#True
#False
#True

# Logical Operators

#Used to combine conditional statements.

# Operator | Meaning                          

# and      | True if both conditions are true 
# or       | True if at least one is true     
# not      | Reverses the condition           

#Example Program

#python

x = 5

print(x > 2 and x < 10)  
print(x > 10 or x == 5)  
print(not(x == 5))   

#Output

#True
#True
#False

# Assignment Operators

#Used to assign values and perform operations with assignment.


#Operator | Meaning                 

# =        | Assign                  
# +=       | Add and assign          
# -=       | Subtract and assign     
# *=       | Multiply and assign     
# /=       | Divide and assign       
# %=       | Modulus and assign      
# **=      | Power and assign        
# //=      | Floor divide and assign 

#Example Program

#python

a = 10
a += 5
a -= 3
a *= 2
a //= 4
print(a)


#Output

#6

# Bitwise Operators

#Bitwise operators work on binary numbers.

#Operator | Meaning     

# &        | AND         
# ^        | XOR         
# ~        | NOT         
# <<       | Left shift  
# >>       | Right shift 

#Example Program

#python

a = 6   # 110
b = 3   # 011

print(a & b)     # AND
print(a | b)     # OR
print(a ^ b)     # XOR
print(~a)        # NOT
print(a << 1)    # Left shift
print(a >> 1)    # Right shift

#Output

#2
#7
#5
#-7
#12
#3

# Task 2:
#Python Task – Conditional Logic (If / Elif / Else)
# Conditional statements are used to perform different actions based on different conditions.
# The primary conditional statements in Python are if, elif, and else.
# Here are some examples along with their outputs:

# Example 1: Check if a number is Even or Odd

num = int(input("Enter a number: "))

if num % 2 == 0:
    print(num, "is Even")
else:
    print(num, "is Odd")

#Sample Output:

#Enter a number: 17
#17 is Odd

# Example 2: Temperature Checker (Hot, Warm, Cold)

temp = float(input("Enter temperature in °C: "))

if temp > 30:
    print("It's Hot outside.")
elif temp >= 20:
    print("The weather is Warm.")
else:
    print("It's Cold outside.")

#Sample Output:

#Enter temperature in °C: 25
#The weather is Warm.

# Example 3: Discount Calculator

amount = float(input("Enter purchase amount: "))

if amount >= 5000:
    print("You get 20% discount!")
elif amount >= 2000:
    print("You get 10% discount!")
else:
    print("No discount available.")

#Sample Output:

#Enter purchase amount: 6500
#You get 20% discount!

# Example 4: Password Strength Checker

password = input("Enter password: ")

if len(password) < 6:
    print("Weak Password")
elif password.isalpha():
    print("Medium Password (only letters)")
elif password.isdigit():
    print("Medium Password (only numbers)")
else:
    print("Strong Password")

#Sample Output:

#Enter password: Sai@123
#Strong Password

# Example 5: Movie Ticket Pricing Based on Age

age = int(input("Enter your age: "))

if age <= 12:
    print("Ticket Price: ₹100")
elif age <= 60:
    print("Ticket Price: ₹200")
else:
    print("Ticket Price: ₹150 (Senior Citizen Discount)")

#Sample Output:
#Enter your age: 65
#Ticket Price: ₹150 (Senior Citizen Discount)
