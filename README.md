# EX-NO-6-Pseudo-Random-Number
## NAME: Senthil Raj G
## REG.NO: 212224100054

# AIM: 
Implementation of Pseudorandom Number Generation Using Standard library

# ALGORITHM:
Start the program and import the required libraries.<br>
Seed the random number generator using the current time(i.e) rand(time(0));<br>
Get the number of randon number to generate.<br>
Pass the value for number of iterations and print the numbers.<br>
End the program.

# PROGRAM:
```c
#include <stdio.h>
#include <stdlib.h>
#include <time.h>

int main() 
{
    int count, min, max;
    printf("Enter the number of random numbers to generate: ");
    scanf("%d", &count);
    printf("Enter the minimum value: ");
    
    scanf("%d", &min);
    printf("Enter the maximum value: ");
    scanf("%d", &max);
    srand(time(NULL));
    printf("Pseudorandom numbers:\n");   
    for (int i = 0; i < count; i++) 
    {
        int random_number = (rand() % (max - min + 1)) + min;
        printf("%d\n", random_number);
    }
    return 0;
}
```

# OUTPUT:
<img width="1550" height="868" alt="image" src="https://github.com/user-attachments/assets/0d32f19e-5636-4434-8e8f-8134ed70de67" />


# RESULT:
Hence the implementation of pseudorandom number generation has successfully created using standard library.
