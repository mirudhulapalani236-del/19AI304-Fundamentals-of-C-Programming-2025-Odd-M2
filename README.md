# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M2
# IAPR-2- Module 2 - FoC
## 3. Implementation of programs using conditional statements.
## 4. Implementation of programs using various control statements.
# Ex.No:6
  Build a C program to input a student’s marks in three subjects (Math, Science, and English). Calculate the average marks and determine the grade using nested if-else statements with safe floating-point comparisons based on the following grading criteria:
    
  A: 90 and above
  
  B: 75 to 89.99
  
  C: 50 to 74.99
  
  F: below 50
  
  The program should display the average marks up to two decimal places and the corresponding grade. 
  
# Date : 
# Aim:
 To build a C program that receives inputs for a student’s marks in three subjects, calculates the average, and determines the grade using nested if-else statements with safe floating-point comparisons.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Declare float variables math, science, english to store marks of each subject.
### Step 4: 
  Declare a float variable average to store the average marks.
### Step 5: 
  Prompt the user to enter marks for Math, Science, and English.
### Step 6: 
  Read the input marks.
### Step 7: 
  Calculate the average marks using the formula:
   
  average=(math + science + english​)/3.0f
### Step 8: 
  Check if average is greater than or equal to 90.0f

  If yes, print Grade A.

  Else, proceed to Step 9.  
### Step 9:
  Check if average is greater than or equal to 75.0f

  If yes, print Grade B.

  Else, proceed to Step 10.
### Step 10:
  Check if average is greater than or equal to 50.0f

  If yes, print Grade C.

  Else, print Grade F.
### Step 11:
  Stop
# Program:#include <stdio.h>

#define EPSILON 1e-6

int main() {
    double math, science, english, average;

    // Input marks for Math, Science, and English
    if (scanf("%lf %lf %lf", &math, &science, &english) != 3) {
        return 0;
    }

    // Calculate average using floating-point division
    average = (math + science + english) / 3.0;

    // Display average marks up to two decimal places
    printf("Average = %.2lf\n", average);

    // Determine grade using nested if-else with safe floating-point comparisons
    if (average >= 90.0 - EPSILON) {
        printf("Grade = A\n");
    } else {
        if (average >= 75.0 - EPSILON) {
            printf("Grade = B\n");
        } else {
            if (average >= 50.0 - EPSILON) {
                printf("Grade = C\n");
            } else {
                printf("Grade = F\n");
            }
        }
    }

    return 0;
}

# Output:
<img width="413" height="188" alt="Screenshot 2026-12-20 193934" src="https://github.com/user-attachments/assets/668c574a-18c1-443c-a3da-50752330e6c6" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.

# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M2
# IAPR-2- Module 2 - FoC
# Ex.No:7
  Develop a C program to display the multiplication table of a given number (15) up to 10.
# Date : 
# Aim:
 To develop a C program that prints the multiplication table of the number 15 up to 10 using a for loop.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Declare an integer variable number and initialize it with 15.
### Step 4: 
  Declare another integer variable i to use as a loop counter.
### Step 5: 
  Use a for loop to iterate from i = 1 to i = 10.
  
  In each iteration:
  
  a. Multiply number by i.
  
  b. Print the result in the format: number x i = result.
### Step 6: 
  Stop

# Program:
#include <stdio.h>

int main() {
    int number = 15;

    for (int i = 1; i <= 10; i++) {
        printf("%d x %d = %d\n", number, i, number * i);
    }

    return 0;
}

# Output:
<img width="451" height="342" alt="Screenshot 2026-12-20 194153" src="https://github.com/user-attachments/assets/f3b95cbe-1db4-4b52-95c1-446ce061c2e1" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.

# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M2
# IAPR-2- Module 2 - FoC
# Ex.No:8
  Develop a C program to check whether a given number is prime or not.
# Date : 
# Aim:
 To develop a C program that determines whether an input number is a prime number using a while loop.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Declare integer variables:
  
  n to store the number entered by the user.
  
  i to use as a counter (initialize to 2).
  
  f as a flag to indicate whether the number is divisible (initialize to 0).
### Step 4: 
  Read the value of n from the user.
### Step 5: 
  Use a while loop to iterate while i <= n-1:
  
  Check if n % i == 0:

  If yes, set f = 1 (number is not prime) and break the loop.
  
  Increment i by 1.
### Step 6: 
  After the loop:
  
  If f == 0, print that the number is prime.
  
  Else, print that the number is not prime.
### Step 7:   
  Stop
# Program:#include <stdio.h>

int main() {
    int n, i = 2, isPrime = 1;

    printf("Enter a positive integer: ");
    scanf("%d", &n);

    // 0 and 1 are not prime numbers
    if (n <= 1) {
        isPrime = 0;
    } else {
        // Check for factors from 2 up to n/2 using a while loop
        while (i <= n / 2) {
            if (n % i == 0) {
                isPrime = 0;
                break; // Exit the loop early if a factor is found
            }
            i++; // Increment the divisor
        }
    }

    if (isPrime == 1) {
        printf("%d is a prime number.\n", n);
    } else {
        printf("%d is not a prime number.\n", n);
    }

    return 0;
}

# Output:
<img width="451" height="342" alt="Screenshot 2026-12-20 194153" src="https://github.com/user-attachments/assets/8a148d90-ab6d-4984-96bf-5434cfa75b4c" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M2
# IAPR-2- Module 2 - FoC
# Ex.No:9
  Generate the C code to display the pattern below.  
 ``` 
 12345  
 2   4  
 3   3  
 4   2  
 54321
 ```
# Date : 
# Aim:
 To build a C program that prints the required numeric pattern for a given value of n using nested loops.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Declare variables i, j, n, and k.
### Step 4: 
  Read the value of n from the user.
### Step 5: 
  Set i = 1.
### Step 6:  
  Repeat the following steps until i > n:
  
  Step 6.1: For j from i to n, print j if i == 1 or j == i, otherwise print a space.
  
  Step 6.2: Set k = j - 2.
  
  Step 6.3: For j from 1 to i - 1, print k if i == n or j == i - 1, otherwise print a space.
  
  Step 6.4: Decrease k after each print.
  
  Step 6.5: Move to the next line.
  
### Step 7: 
  Increase i and repeat Step 6.
### Step 8:   
  Stop
# Program:#include <stdio.h>

int main() {
    int n, i, j;

    // Input the size of the pattern (enter 5 for the exact sample output)
    printf("Enter the value of n: ");
    scanf("%d", &n);

    for (i = 1; i <= n; i++) {
        for (j = 1; j <= n; j++) {
            if (i == 1) {
                // First row: 1 to n
                printf("%d", j);
            } else if (i == n) {
                // Last row: n down to 1
                printf("%d", n - j + 1);
            } else if (j == 1) {
                // First column: current row number
                printf("%d", i);
            } else if (j == n) {
                // Last column: n - current row + 1
                printf("%d", n - i + 1);
            } else {
                // Hollow middle area
                printf(" ");
            }
        }
        printf("\n");
    }

    return 0;
}


  
  # Output:
  <img width="508" height="236" alt="Screenshot 2026-12-20 195238" src="https://github.com/user-attachments/assets/b8c8aab6-ccb6-44ce-a10b-4e60e3977760" />


# Result: 
  Thus, the program was implemented and executed successfully, and the required output was obtained.

  
# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M2
# IAPR-2- Module 2 - FoC
# Ex.No:10
  Generate the C code to display the pattern below.  
  
 0
 
 7  0  7
 
 6  7  0  7  6
 
 5  6  7  0  7  6  5
 
 4  5  6  7  0  7  6  5  4
 
 3  4  5  6  7  0  7  6  5  4  3
 
 2  3  4  5  6  7  0  7  6  5  4  3  2
 
 1  2  3  4  5  6  7  0  7  6  5  4  3  2  1

# Aim: 
  To formulate a C program to print a symmetric numeric pattern in which each row contains an increasing sequence of numbers from the row value up to 7, followed by 0 in the center, and then a decreasing sequence of numbers back to the row value.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Declare integer variables i and j.
### Step 4: 
  Print 0 on the first line.
### Step 5:
  Set i = 7.
### Step 6:
   Repeat Steps 6.1 to 6.4 while `i >= 1`:

   Step 6.1: For `j = i` to `7`, print `j`.

   Step 6.2: Print `0` in the center.

   Step 6.3: For `j = 7` down to `i`, print `j`.

   Step 6.4: Move to the next line.
### Step 7:
  Decrease i by 1 and go back to Step 6.
### Step 8:
  Stop
## program:
#include <stdio.h>

int main(void) {
    int rows = 8;

    for (int i = 1; i <= rows; i++) {
        printf("0 ");

        /* Descending part: 7 down to (9 - i), capped at 1 */
        int min_val = 9 - i;
        if (min_val < 1) {
            min_val = 1;
        }

        for (int j = 7; j >= min_val; j--) {
            printf("%d ", j);
        }

        /* Ascending part: (min_val + 1) up to 7 */
        for (int j = min_val + 1; j <= 7; j++) {
            printf("%d ", j);
        }

        printf("\n");
    }

    return 0;
}
## output:
<img width="442" height="295" alt="Screenshot 2026-12-20 194837" src="https://github.com/user-attachments/assets/6e393302-3051-4b66-8156-eb7d8d3491cc" />

# Result:
  Thus, the program was implemented and executed successfully, and the required output was obtained.

