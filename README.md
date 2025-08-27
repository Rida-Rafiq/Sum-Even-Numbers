# Sum-Even-Numbers
A C program that calculates the sum of all even numbers from 1 to N (where N is entered by the user). This program demonstrates the use of a while loop, arithmetic operations, and incremental logic.
# Sum of Even Numbers in C

This C program calculates the **sum of even numbers** from 1 to N, where N is entered by the user.  
It uses a `while` loop to iterate through even numbers and accumulate their sum.

## Features

- Takes user input for N
- Uses `while` loop to add even numbers
- Demonstrates loop control and arithmetic operations in C
- Beginner-friendly program for practicing loops and condition logic

## Code Example

```c
#include <stdio.h>

int main() {
    int N, i = 2, sum = 0;
    printf("Enter N: ");
    scanf("%d", &N);

    while(i <= N) {
        sum += i;
        i += 2;  // jump to next even
    }

    printf("Sum of even numbers = %d\n", sum);
    return 0;
}
