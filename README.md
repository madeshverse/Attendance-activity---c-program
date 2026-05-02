# Attendance-activity---c-program

1. Write a c program to print all prime numbers between two limits.
Code:
```
#include <stdio.h>

int main() {
    int start, end, i, j, isPrime;

    printf("Enter start and end: ");
    scanf("%d %d", &start, &end);

    for(i = start; i <= end; i++) {
        if(i < 2) continue;

        isPrime = 1;
        for(j = 2; j <= i / 2; j++) {
            if(i % j == 0) {
                isPrime = 0;
                break;
            }
        }

        if(isPrime)
            printf("%d ", i);
    }

    return 0;
}
```
Output:
```
11 13 17 19
```
2. Write a c program to count the number of digits in a number.

```
Code:
#include <stdio.h>

int main() {
    int num, count = 0;

    printf("Enter a number: ");
    scanf("%d", &num);

    if(num == 0) count = 1;

    while(num != 0) {
        count++;
        num /= 10;
    }

    printf("Number of digits = %d", count);

    return 0;
}
```
Output:
```
Number of digits = 5
```
3. Write a c program to print the alphabet S in n x n matrix.

Code:
```
#include <stdio.h>

int main() {
    int n, i, j;

    printf("Enter size: ");
    scanf("%d", &n);

    for(i = 0; i < n; i++) {
        for(j = 0; j < n; j++) {
            if(i == 0 || i == n/2 || i == n-1 ||
               (i < n/2 && j == 0) ||
               (i > n/2 && j == n-1))
                printf("*");
            else
                printf(" ");
        }
        printf("\n");
    }

    return 0;
}
```
Output:
```
*****
*    
*****
    *
*****
```
4. Write a c program to print the pyramid pattern.

   *
  ***
 *****
*******
Code:
```
#include <stdio.h>

int main() {
    int n, i, j;

    printf("Enter number of rows: ");
    scanf("%d", &n);

    for(i = 1; i <= n; i++) {
        for(j = 1; j <= n - i; j++)
            printf(" ");

        for(j = 1; j <= (2*i - 1); j++)
            printf("*");

        printf("\n");
    }

    return 0;
}
```
Output:
```
   *
  ***
 *****
*******
```
5. Write a c program to find GCD of two numbers using loop.
```
#include <stdio.h>

int main() {
    int a, b, gcd, i;

    printf("Enter two numbers: ");
    scanf("%d %d", &a, &b);

    for(i = 1; i <= a && i <= b; i++) {
        if(a % i == 0 && b % i == 0)
            gcd = i;
    }

    printf("GCD = %d", gcd);

    return 0;
}
```
Output:
```
GCD = 6
```
