# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M1
# IAPR-1- Module 1 - FoC
## 1. Implementation of basic C programs using Literals,Consonants, Variables, Data types.
## 2. Implementation of different categories of operators.
# Ex.No:1
  Build a C program to demonstrate the usage of different types of literals: integer, float, character, and string.  
# Date : 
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
# Program#include <stdio.h>

int main() {
    int i;
    float f;
    char c;
    char s[50];

    printf("Enter an integer: ");
    scanf("%d", &i);

    printf("Enter a float: ");
    scanf("%f", &f);

    printf("Enter a character: ");
    scanf(" %c", &c); // Space before %c ignores the leftover newline character

    printf("Enter a string: ");
    scanf(" %[^\n]", s); // Reads string with spaces until Enter is pressed

    printf("\n--- Output ---\n");
    printf("Integer: %d | Size: %zu bytes\n", i, sizeof(i));
    printf("Float: %.2f | Size: %zu bytes\n", f, sizeof(f));
    printf("Character: %c | Size: %zu byte\n", c, sizeof(c));
    printf("String: %s | Size: %zu bytes\n", s, sizeof(s));

    return 0;
}

# Output:<img width="1253" height="680" alt="WhatsApp Image 2026-12-19 at 8 38 29 PM" src="https://github.com/user-attachments/assets/1a076223-c118-4ffa-80cf-6dc9b46a5186" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd
# IAPR-1- Module 1 - FoC
# Ex.No:2
  Build a C program to display the value of a macro constant and a constant variable.
# Date : 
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
# Program:#include <stdio.h>

#define PI 3.14159

int main() {
    const int DAYS = 7;
    float radius, area;

    printf("Enter the radius of a circle: ");
    scanf("%f", &radius);

    area = PI * radius * radius;

    printf("\n--- Output ---\n");
    printf("Value of macro constant PI: %.5f\n", PI);
    printf("Value of constant variable DAYS: %d\n", DAYS);
    printf("Area of circle with radius %.2f: %.2f\n", radius, area);

    return 0;
}
# Output:<img width="1261" height="693" alt="WhatsApp Image 2026-12-19 at 8 45 33 PM" src="https://github.com/user-attachments/assets/b8cbcd0e-9eb4-4f56-b228-82b7baf349ba" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd
# IAPR-1- Module 1 - FoC
# Ex.No:3
  Build a C program to demonstrate the use of different data types such as int, float, double, and char, and display their values using printf().
# Date : 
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
# Program:#include <stdio.h>

int main() {
    int i;
    float f;
    double d;
    char c;

    printf("Enter an integer: ");
    scanf("%d", &i);

    printf("Enter a float: ");
    scanf("%f", &f);

    printf("Enter a double: ");
    scanf("%lf", &d);

    printf("Enter a character: ");
    scanf(" %c", &c); // Space before %c ignores the leftover newline character

    printf("\n--- Output ---\n");
    printf("Integer: %d\n", i);
    printf("Float: %.2f\n", f);
    printf("Double: %.6lf\n", d);
    printf("Character: %c\n", c);

    return 0;
}
# Output:<img width="1225" height="585" alt="WhatsApp Image 2026-12-19 at 8 52 22 PM" src="https://github.com/user-attachments/assets/eb3b9500-c64e-4cb5-8581-b2f80432e40d" />

# Result: 

# 19AI304-Fundamentals-of-C-Programming-2025-Odd
# IAPR-1- Module 1 - FoC
# Ex.No:4
  Build a C program to perform arithmetic and bitwise operations on two integers entered by the user. The program should display: Arithmetic operations: addition, subtraction, multiplication, division, and remainder. Bitwise operations: AND, OR, XOR, left shift, right shift, and NOT.
# Date : 
# Aim:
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
# Program:#include <stdio.h>

int main() {
    int a, b;

    printf("Enter two integers: ");
    scanf("%d %d", &a, &b);

    printf("\n--- Arithmetic Operations ---\n");
    printf("Sum (a + b): %d\n", a + b);
    printf("Difference (a - b): %d\n", a - b);
    printf("Product (a * b): %d\n", a * b);
    if (b != 0) {
        printf("Quotient (a / b): %d\n", a / b);
        printf("Remainder (a %% b): %d\n", a % b);
    } else {
        printf("Division and remainder by zero are undefined.\n");
    }

    printf("\n--- Bitwise Operations ---\n");
    printf("AND (a & b): %d\n", a & b);
    printf("OR (a | b): %d\n", a | b);
    printf("XOR (a ^ b): %d\n", a ^ b);
    printf("Left shift (a << b): %d\n", a << b);
    printf("Right shift (a >> b): %d\n", a >> b);
    printf("NOT (~a): %d\n", ~a);
    printf("NOT (~b): %d\n", ~b);

    return 0;
}
# Output:<img width="1271" height="701" alt="WhatsApp Image 2026-12-19 at 8 55 52 PM" src="https://github.com/user-attachments/assets/0ddc0109-7030-4229-8da0-ac84702691c9" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd
# IAPR-1- Module 1 - FoC
# Ex.No:5
  Develop a C program to check whether a given character is a vowel, consonant, digit, or special symbol using the ternary operator.
# Date : 
# Aim:
  To develop and implement a C program that classifies a character as a vowel, consonant, digit, or special symbol using the ternary operator.
# Algorithm:
### Step 1:
  Start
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
# Program:#include <stdio.h>

int main() {
    char ch;

    printf("Enter a character: ");
    scanf(" %c", &ch);

    printf("\n--- Output ---\n");
    (ch >= '0' && ch <= '9') ? printf("Digit\n") :
    ((ch >= 'A' && ch <= 'Z') || (ch >= 'a' && ch <= 'z')) ?
        ((ch == 'a' || ch == 'e' || ch == 'i' || ch == 'o' || ch == 'u' ||
          ch == 'A' || ch == 'E' || ch == 'I' || ch == 'O' || ch == 'U')
            ? printf("Vowel\n")
            : printf("Consonant\n"))
    : printf("Special Symbol\n");

    return 0;
}
# Output:<img width="1266" height="698" alt="WhatsApp Image 2026-12-19 at 9 00 05 PM" src="https://github.com/user-attachments/assets/7bea8040-60fd-4254-b5cf-8c7602fbbdfc" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


