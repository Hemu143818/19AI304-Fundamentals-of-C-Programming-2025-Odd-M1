# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M1
# IAPR-1- Module 1 - FoC
## 1. Implementation of basic C programs using Literals,Consonants, Variables, Data types.
## 2. Implementation of different categories of operators.
# Ex.No:1
  Build a C program to demonstrate the usage of different types of literals: integer, float, character, and string.  
# Date : 13-11-202513-11-2025
# Aim:
To build a C program that prints integer, float,character, and string literals on the console using the printf() function.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Inside the main() function, use printf() to display each literal along with its size in bytes using sizeof() :
  
   3.1 Integer literal (e.g., 10) using `%d`
   
   3.2 Float literal (e.g., 3.14) using `%f`
   
   3.3 Character literal (e.g., 'A') using `%c`
   
   3.4 String literal (e.g., "Hello C") using `%s`
   
### Step 4: 
   Stop
# Program:
~~~
#include <stdio.h>

int main() {
    int intLiteral = 10;
    float floatLiteral = 3.14;
    char charLiteral = 'A';
    char stringLiteral[] = "Hello C";

    printf("Integer literal: %d, Size: %lu bytes\n", intLiteral, sizeof(intLiteral));
    printf("Float literal: %f, Size: %lu bytes\n", floatLiteral, sizeof(floatLiteral));
    printf("Character literal: %c, Size: %lu bytes\n", charLiteral, sizeof(charLiteral));
    printf("String literal: %s, Size: %lu bytes\n", stringLiteral, sizeof(stringLiteral));

    return 0;
}
~~~
# Output:
<img width="483" height="235" alt="image" src="https://github.com/user-attachments/assets/98a951be-6a8f-48fd-a030-bdefd1e9cb14" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.
