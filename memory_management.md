# **C Memory Management**
Memory management is the process of handling how much memory a program uses through different operations
## Memory in C
Understanding how memory works in C is important. When you create a basic variable, C will automatically reserve space for that variable. An int variable for example, will typically occupy 4 bytes of memory, while a double variable will occupy 8 bytes of memory.<br> You can use the size of operator to find the size of different types.
```c
#include <stdio.h>

int main(){
    int myInt;
    float myFloat;
    double myDouble;
    char myChar;

    printf("%zu\n", sizeof(myInt)); // 4 bytes
    printf("%zu\n", sizeof(myFloat)); // 4 bytes
    printf("%zu\n", sizeof(myDouble)); // 8 bytes
    printf("%zu\n", sizeof(myChar)); // 1 bytes
    return 0;
}
```
```text
4
4
8
1 
```
## Why is it important to know?
If you create a program that occupies too much, or unnecessary memory, it can result in slow and poor performance.<br>In C, you have to manage memory yourself. It is a complicated task, but is also quite powerful when used correctly. Properly managing the computer memory is optimizes the performance of hte program, so it is useful that you know how to release memory when it is no longer required and only use as little as necessary for the task.<br>In previous chapters you learned about memory addresses and pointers.Both have an importance when it comes to memory management, since it is possible to work directly with memory through pointers.<br>But be careful, pointers must be handled with care, since it is possible to damage data stored in other memory addresses.
## Memory Management
Memory management is the process of handling how much memory a program uses through allocation, reallocation and deallocation (often reffered to as "freeing"). We will introduce each of these topics in the following chapters.<br>These are the steps when you work with dynamic memory:

| steps | |
| --- | --- |
| 1.Allocate **malloc() / calloc()** |
| 2.Access **ptr[0] = 12** -> | -> 3.Reallocate **realloc()** |
| 4.Free **free()** | |
---
# **Allocate Memory**
The process of reserving memory is called allocation. The way to allocate memory depends on the type of memory.<br>C has two types of memory: Static memory and dynamic memory
## Static Memory
Static memory is memory where the size is decided before the program runs. Allocation of static memory is also known as compile time memory allocation.<br>C automatically reserves memory for the variables you create. The size is decided when th program is compiled, and it cannot change while the program runs.<br>For example, if you create an integer array of 20 students, C will reserve space for 20 elements which is typically 80 bytes of memory(20 * 4)
```c
#include <stdio.h>

int main(){
    int students[20];
    printf("%zu bytes", sizeof(students));
    return 0;
}
```
```text
80 bytes
```
But when the course starts, it turns out only 12 students are attending. Then you have wasted the space of 8 unused elements.<br>Since you are not able to change the size of the array, you are left with unnecessary reserved memory. Note that the program will still run, and it is not damaged in any way. But if your program contains a lot of this kind of code, it may run slower thant it optimally could.<br>If you want better control of allocated memory, take a look at Dynamic Memory below.
## Dynamic memory
Dynamic memory is memory that is allocated after the program start running. Allocation of dynamic memory can also be referred to as *runtime memory allocation*. <br>
Unlike with static memory, you have full control over how much memory is being used at any time. You can write code to determine how much memory you need and allocate<br>Dynamic memory does not belong to a variable, it can only be accessed with pointers.<br>To allocate dyanamic memory, you can use the malloc() or calloc() functions. It is necessary to include the <stdlib.h> header to use them. The malloc() and calloc() functions allocate some memory and return a pointer to its address.
```c
int *ptr1 = malloc(size);
int *ptr2 = calloc(amount, size);
```
The malloc() function has one parameter, size which specifies how much memory to allocate measured in bytes.<br>The calloc() function has two parameters:

- amount - Specifies the amount of items to allocate
- size - Specifies the size of each item measured in bytes

**Note:** The data in the memory allocated by allocated by malloc() is unpredictable. To avoid unexpected values, make sure to write something into the memory before reading it.<br>Unlike malloc(), the calloc() function writes zeroes into all the allocated memory.However, this makes calloc() slightly less efficient.<br>The best way to allocate the right amount of memory for a data type is to use the sizeof operator
```c
int *ptr, *ptr;
ptr1 = malloc(sizeof(*ptr1));
ptr2 = calloc(1, sizeof(*ptr2));
```
Be careful: sizeof(*ptr1) tells C to measure the size of the data at the address. If you forget the * and write sizeof(ptr1) instead, it will measure the size of the pointer itself, which is the (usually) 8 bytes that are needed to store a memory address.<br>
Note: The sizeof operator cannot measure how much dynamic memory is allocated. When measuring dynamic memory, it only tells you the size of the data type of the memory. For example, if you reserve space for 5 float values, the sizeof operator will return 4, which is the number of bytes needed for a single float value.<br>
Let's use dynamic memory to improve the students example above.<br>As noted previously, we cannot use sizeof to measure how much memory was allocated, we have to calculate that by multiplying the amount of items by the size of the data type.
```c
#include <stdio.h>
#include <stdlib.h>
int main(){
    int *students;
    int numStudents = 12;
    students = calloc(numStudents, sizeof(*students));
    printf("%zu", numStudents * sizeof(*students));
    return 0;
}
```
```text
48
```
## Notes
When working with dynamic memory allocation, you should also check for errors and free memory at end of the program. You will learn more about this in the next chapters.
## Stack Memory
For completeness, it is worth mentioning stack memory. Stack memory is reserved for variables that declared inside functions (like the students array in main() ). Just like static memory, its size is decided before the program runs, and C handles it automatically, you do not need to allocate or free it yourself.<br>When a function is called, stack memory is allocated for the variables in the function. When the function returns the stack memory is freed.<br>It is good to be aware of stack memory to be able to handle the memory usage of nested function calls and recursion. Recursion that repeats itself too many times may take up too much stack memory. When that happens it is called a stack overflow.

---
# **C Access Memory**
## Access Dynamic Memory
Dynamic memory behaves like an array, with its data type specified by the type of the pointer.<br>As with arrays, to access an element in dynamic memory, refer to its index number.
```c
ptr[0] = 12
```
You can also dereference the pointer to access the first element
```c
*ptr = 12;
```
**Example**
```c
#include <stdio.h>
#include <stdlib.h>
int main(){
    // Allocate memory
    int *ptr;
    ptr = calloc(4, sizeof(*ptr));

    // Write to the memory
    *ptr = 2;
    ptr[1] = 4;
    ptr[2] = 6;

    // Read from the memory
    printf("%d\n", *ptr);
    printf("%d %d %d",ptr[1], ptr[2], ptr[3]);
    return 0;
}
```
```text
2                                                                                                                       4 6 0 
```
ptr[3] prints 0, because calloc() writes zeroes into all of the memory it allocates.
## A note about data types
Dynamic memory does not have its own data type it is just a sequence of bytes. The data in the memory can be interpreted as a type based on the data type of the pointer.<br> In this example a pointer to four bytes can be interpreted as one int value (4 bytes) or as an array of 4 char values (1 byte each)
```c
#include <stdio.h>
#include <stdlib.h>
int main(){
    int *ptr1 = malloc(4);
    char *ptr2 = (char*)ptr1;
    ptr1[0] = 1684234849;
    printf("%d is %c %c %c %c", *ptr1, ptr2[0], ptr2[1], ptr2[2], ptr2[3]);
    return 0;
}
```
```text
1684234849 is a b c d
```
On most computers, the four bytes of the number 1684234849 are the character codes for a, b, c and d. That is why the same memory can be read as one int, or as four char values.

---
# **C Reallocate Memory**
## Reallocate Memory
If the amount of memory you reserved in not enough, you can reallocate it to make it larger.<br>Reallocating reserves a different (usually larger) amount of memory while keeping the data that was stored in it><br>You can change the size of allocated memory with the realoc() function:<br>The realloc() function takes tow parameters:
```c
int *ptr2 = realloc(ptr1, size);
```
- The first parameter is a ponter to the memory that is being resized.
- The second parameter specifies the new size of allocated memory, measured in bytes.

The realloc() function tries to resize the memory at ptr1 and return the same memory address. If it cannot resize the memory at the current then it will allocate memory at a different address and return the new address instead.<br>
**Note:** When realloc() returns a different memory address, the memory at the original address is no longer reserved and it is not safe to use.When the reallocation is done it is good to assign the new pointer to the previous variable so that the old pointer cannot be used accidentally.<br> **Example** <br> Increase the size of allocated memory:
```c
#include <stdio.h>
#include <stdlib.h>

int main(){
    int *ptr1, *ptr2, size;

    // Allocate memory for four integers
    size = 4 * sizeof(*ptr1);
    ptr1 = malloc(size);

    printf("%d bytes allocated at address %p \n", size, ptr1);

    // Resize the memory to hold six intergers
    size = 6 * sizeof(*ptr1);
    ptr2 = realloc(ptr1, size);

    printf("%d bytes reallocated at address %p \n", size, ptr2);
}
```
```text
16 bytes allocated at address 000001E2B4D642D0
24 bytes reallocated at address 000001E2B4D64570
```
## NULL Pointer & Error Checking
The realloc() function returns a NULL pointer if is not able to allocate more memory. This is very unlikely, but it is worth keeping in mind when you need your code to be failproof.<br>The following example checks whether realloc() is able to resize the memory or not, by checking for a NULL pointer.<br> **Example** <br> Check for a NULL pointer.
```c
#include <stdio.h>
#include <stdlib.h>

int main(){
    int *ptr1, *ptr2;

    // Allocate memory
    ptr1 = malloc(4);

    // Attempt to resize the memory
    ptr2 = realloc(ptr1, 8);

    // Check whether realloc is able to resize the memory or not
    if (ptr2 == NULL){
        // If reallocation fails
        printf("Failed. Unable to resize memory");
    } else {
        // If reallocation is succesful
        printf("Success. 8 bytes reallocated at address %p \n", ptr2);
        ptr1 = ptr2; // Update ptr1 to point to the newly allocated memory
        }
}

```
```text
Success. 8 bytes reallocated at address 000001DADB629170
```
**Note:** You should always include error checking (if pointer == NULL) when allocating memory.<br>**Note** You should always free, or release, allocated memory when you are done using it. This is important to make sure that your program behaves as expected, but it will also make it more maintainable and efficient.<br>To free memory, simply use free() function.<br> **Example** <br> Free allocated memory
```c
// free allocated memory
free(ptr1):
```
