# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M1
## 1. Implementation of basic C programs using Literals,Consonants, Variables, Data types.
## 2. Implementation of different categories of operators.
# Ex.No:1
  Build a C program to demonstrate the usage of different types of literals: integer, float, character, and string.  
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
```
#include <stdio.h>

int main() {
    printf("Integer Literal: %d (Size: %lu bytes)\n", 10, sizeof(10));
    printf("Float Literal: %.2f (Size: %lu bytes)\n", 3.14, sizeof(3.14f));
    printf("Character Literal: %c (Size: %lu bytes)\n", 'A', sizeof('A'));
    printf("String Literal: %s (Size: %lu bytes)\n", "Hello C", sizeof("Hello C"));

    return 0;
}
```
# Output:
<img width="1210" height="397" alt="Screenshot 2026-10-15 114515" src="https://github.com/user-attachments/assets/a8dcece8-fdf4-4a77-8bf8-2bf8fdd0a47b" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd
Module 1 - FoC
# Ex.No:2
  Build a C program to display the value of a macro constant and a constant variable.
# Aim:
  To build a C program that demonstrates the use of macro constants and constant variables.
# Algorithm:
### Step 1:
  Start  
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Define a macro constant `PI` with value `3.14159` using `#define`.
### Step 4: 
   Inside `main()`:
   
   4.1 Declare a constant integer variable `DAYS`
   
   4.2 Initialize it with the value `7`
   
### Step 5:  
  Use `printf()` to display the values of `PI` and `DAYS`.     
### Step 6:  
  Stop
# Program:
```
#include <stdio.h>

#define PI 3.14159

int main() {
    const int DAYS = 7;

    printf("Macro Constant PI = %f\n", PI);
    printf("Constant Variable DAYS = %d\n", DAYS);

    return 0;
}
```
# Output:
<img width="1153" height="412" alt="Screenshot 2026-10-15 114716" src="https://github.com/user-attachments/assets/7800dc29-76e2-4ccc-83da-3763de7193a8" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.



# 19A# 19AI304-Fundamentals-of-C-Programming-2025-Odd
#  Module 1 - FoC
# Ex.No:3
  Build a C program to demonstrate the use of different data types such as int, float, double, and char, and display their values using printf().

# Aim:
  To build a C program that declares variables of various data types—integer, float, double, and character—initializes them, and prints their values on the screen.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Inside main(), declare and initialize variables of types int, float, double, and char.
### Step 4: 
   Display their values using printf().
### Step 5:    
   Stop
# Program:
```
#include <stdio.h>

int main() {
    int a = 25;
    float b = 12.34f;
    double c = 123.456789;
    char d = 'X';

    printf("Integer: %d\n", a);
    printf("Float: %.2f\n", b);
    printf("Double: %.6lf\n", c);
    printf("Character: %c\n", d);

    return 0;
}
```
# Output:
<img width="1142" height="518" alt="Screenshot 2026-10-15 114831" src="https://github.com/user-attachments/assets/631a17a2-af41-4566-8537-750496d5aeb1" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.
I304-Fundamentals-of-C-Programming-2025-Odd
  To build a C program that takes two integers as input and demonstrates the arithmetic and bitwise operations, displaying the results of each operation.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Declare two integer variables a and b.
### Step 4: 
   Prompt the user to enter two integers and read the input using scanf().
### Step 5:    
   Perform arithmetic operations on a and b:
   #### Sum (a + b)
   #### Difference (a - b)
   #### Product (a * b)
   #### Quotient (a / b)
   #### Remainder (a % b)
### Step 6: 
  Perform bitwise operations on a and b:
  #### AND (a &amp; b)
  #### OR (a | b)
  #### XOR (a ^ b)
  #### Left shift (a << b)
  #### Right shift (a >> b)
  #### Bitwise NOT of a (~a) and b (~b)
### Step 7:   
  Display the results of all operations using printf().
### Step 8:   
  Stop
# Program:
```
#include <stdio.h>

int main() {
    int a, b;

    printf("Enter two integers: ");
    scanf("%d %d", &a, &b);

    // Arithmetic operations
    printf("\nArithmetic Operations:\n");
    printf("Sum = %d\n", a + b);
    printf("Difference = %d\n", a - b);
    printf("Product = %d\n", a * b);
    printf("Quotient = %d\n", a / b);
    printf("Remainder = %d\n", a % b);

    // Bitwise operations
    printf("\nBitwise Operations:\n");
    printf("AND = %d\n", a & b);
    printf("OR = %d\n", a | b);
    printf("XOR = %d\n", a ^ b);
    printf("Left Shift (a << b) = %d\n", a << b);
    printf("Right Shift (a >> b) = %d\n", a >> b);
    printf("NOT of a = %d\n", ~a);
    printf("NOT of b = %d\n", ~b);

    return 0;
}
```
# Output:
<img width="1125" height="676" alt="Screenshot 2026-10-15 115059" src="https://github.com/user-attachments/assets/b10ba1be-bad5-40b4-9e84-7096be6997e1" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.
# 19AI304-Fundamentals-of-C-Programming-2025-Odd
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Input a character ch from the user.
### Step 4: 
   Check if ch is a digit ('0' to '9').
   
   If true → Print "Digit" → Go to Step 8.
   
   If false → Go to Step 5.
   
### Step 5:    
   Check if ch is an alphabet letter ('A' - 'Z' or 'a' – 'z').
   
   If true → Go to Step 6.
   
   If false → Go to Step 7.
   
### Step 6: 
   Check if ch is a vowel (a, e, i, o, u or A, E, I, O, U).
   
   If true → Print "Vowel" → Go to Step 8.
   
   If false → Print "Consonant" → Go to Step 8.
   
### Step 7:   
   Print "Special Symbol".
### Step 8:   
  Stop
# Program:
```
#include <stdio.h>

int main() {
    char ch;
    
    printf("Enter a character: ");
    scanf("%c", &ch);

    (ch >= '0' && ch <= '9') ?
        printf("Digit\n") :

    ((ch >= 'A' && ch <= 'Z') || (ch >= 'a' && ch <= 'z')) ?
        ((ch=='a'||ch=='e'||ch=='i'||ch=='o'||ch=='u'||
          ch=='A'||ch=='E'||ch=='I'||ch=='O'||ch=='U') ?
            printf("Vowel\n") :
            printf("Consonant\n")) :
            
    printf("Special Symbol\n");

    return 0;
}
```
# Output:
<img width="1003" height="530" alt="Screenshot 2026-10-15 115253" src="https://github.com/user-attachments/assets/a51cbd1d-aab9-4ae0-9f88-d585c5adb38b" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.

