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

---
# **C Debugging**
## Debugging
Debugging is the process of finding and fixing errors (bugs) in your program.<br>
Bugs are mistakes that make your program crash, behave incorectly, or give the wrong output.<br>
Before you start debugging, make sure your code is clean and organized
- Use proper indentation to keep the structure clear
- Give your variables clear, meaningful names that describe what they store

Clean code is easier to read - and easiet to debug!<br>In the sections below, we'll introduce several common debugging techniques.
## 1. Print Debugging
Use printf() to print values at different points in your code to see whats going wrong:
```c
int x = 10;
int y = 0;
printf("Before division.\n"); // Debug output
int z = x / y  // Crashes (division by zero)
printf("After division.\n") // Never runs
```
If you dont't see "After division" the program crashed at x/y
## 2. Check variable values
Print variables to see if they are what you expect.
```c
int x = 10;
int y = 5;
int result = x - y;
printf("Result: %d\n", result); // Result: 5
```
Expected 15? That means the logic is wrong: try using x + y instead.
## 3. Use a Debugger Tool
IDEs like visual Studio, Code::Blocks, and VS Code have built in debuggers that work with C. These tools let you:
- Pause your program using breakpoints
- Step through your code line by line
- Watch variables and see unexpected values as they change

Some bugs are hard to see by just reading the code.
Imagine we want to add the numbers 10, 20, and 30. The result should be 60, but code below prints the wrong sum. Step through it like a debugger, and watch the variables.
```c
int numbers[] = {10, 20, 30};
int sum = 0;

for (int i = 1; i < 3; i++){
    sum = sum + numbers[i];
}
printf("sum: %d\n", sum);
```
*Tip:* Start with printf() debugging. Once you're comfortable, explore your IDEs debugger to get even better insights into your code.
## 4. Learn from Error Messages
The C compiler and runtime errors often tell you what went wrong and where. For example
```c
error: expected ',' or ';' before 'printf'
```
Easy solution: Fix the missing semicolon!<br>
In the Errors chapter, you can see the whole error message, and how to learn how to find the line where the error is.
## Debugging with Safe Checks
Some bugs, like dividing by zero (used in the first example of this page), are known to cause crashes<br>If you know an operation could fail, you can check for it in advance and avoid the crash.
```c
int main(){
    int x = 10;
    int y = 0;

    printf("Before division\n");

    if (y != 0){
        // Check that y is not zero before dividing
        int z = x / y;
        printf("Result: %d\n", z);
    } else {
        printf("Error: Division by zero!\n");
        // Print error message instead of crashing
    }
    printf("After division");
    return 0;
}
```
Now, Instead of crashing, the program prints an error message and continues running. This is an important part of writing safe, debuggable code.
## Out-of-Bounds Arrays Access
Accessing elements outside the array is another common mistake.<br>In the example below, we use printf() to check the index value before using it
```c
int main(){
    int numbers[3] = {10, 20, 30};
    int index = 5;

    printf("Index = %d\n", index);
    if (index >= 0 && index < 3){
        // Make sure the index is within the valid range (0 to 2)
        printf("value = %d\n", numbers[index]);
    } else {
        printf("Error: Index out of bounds!\n");
    }
    return 0;
}
```
## summary
- Use printf() to print values and trace your code.
- Read error messages carefully - they often tell you what went wrong and where.
- Adds check (like if (y != 0)) to avoid crashes before they happen.
- Use an IDE's debugger when you're ready for deeper debugging
- Debugging helps you understand your program better and fix problems faster.
## Error Handling
While debuggin is about finding and fixing mistakes in your code during development, error handling is a way to deal with problems while the program is running, and run specific code when something goes wrong.