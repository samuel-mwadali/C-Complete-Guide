# **C Errors**
## Errors
Even experienced C developers make mistakes. The key is learning how to spot and fix them!<br>
These pages cover common errors and helpful debugging tips to help you understand whats going wrong and how to fix it.
## Common Compile Time Errors
Compile-time errors are mistakes that prevent your program from compiling.
### 1. Missing semicolon
```c
#include <stdio.h>
int main(){
    int x = 5;
    printf("%d", x);
    return 0;
}
```
```text
prog.c In function 'main':
prog.c:5:3: error: expected ','
```
*Tip:* The error message also tells you where the error is prog.c:5:3 means line 5, column 3, and the ^ marks the spot. Notice that the semicolon is missing on line 4, but the error is reported on lin 5, where the compiler first noticed that something was missing. If you cannot find the error on the line the compiler shows, look at the line before it.
### 2. Using undeclared variables
**Example**
```c
# include <stdio.h>

int main(){
    printf("%d", myVar);
    return 0;
}
```
```text
result
error: 'myVar' undeclared
```
### 3. Mismatched types
// assigning text to an int
```c
# include <stdio.h>

int main(){
    int x = "Hello";
    return 0;
}
```
```text
error: initialization makes interger from pointer without a cast
```
## Common Runtime Errors
Runtime errors occur when the program compiles but crashes or behaves unexepectedly
### 1. Dividing by zero:
Dividing an interger by zero usually makes the program crash:<br> **Example**
```c
#include <stdio.h>
int main() {
    int x = 10;
    int y = 0;
    int result = x/y;
    printf("%d\n", result); // not possible
    return 0;
}
```
### 2. Accessing out-of-bounds array elements:

C does not check if the index exists, so the example below may print a random number or make the program crash.
```c
#include <stdio.h>

int main(){
    int numbers[3] = {1, 2, 3};
    printf("%d\n", numbers[8]); // element does not exist
    return 0;
}
```
### 3. Using freed memory
The example below may print 10, a random number or crash. This is called undefined behaviour C does not say what will happen, so you cannot trust the result.
```c
#include <stdio.h>
#include <stdlib.h>

int main(){
    int* ptr = malloc(sizeof(int));
    *ptr = 10;
    free(ptr);
    printf("%d\n", *ptr); // Undefined behavoir - accessing memory that was freed
    return 0;
}
```
## Good habits to Avoid Errors
- Always initialize your variables
- Use meaningful variable names
- Keep your code clean and use indentation to stay organized
- Keep functions short and focused
- Check if loops or conditions are running as expected
- Read error messages carefully - they often tell you exactly where the problem is 

In the next chapter, you will learn how to debug your code - how to find and fix bugs and errors in your c program