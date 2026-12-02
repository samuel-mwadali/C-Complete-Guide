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
# **C Deallocate Memory**
## Deallocate (free) Memory
When you no longer need a block of memory you should deallocate it. Deallocation is also referred to as "freeing" the memory.<br>Dynamic memory stays reserved until it is deallocated or until the program ends.<br>Once the memory is deallocated, it can be used again, for example when another part of your program allocates memory.
## Free Memory
To deallocate memory, use the free() function.
```c
free(pointer);
```
The pointer parameter is a pointer to the address of the memory to be deallocated.
```c
int *ptr;
ptr = malloc(sizeof(*ptr));

free(ptr);
ptr = NULL;
```
It is considered a good practice to set a pointer to NULL after freeing memory so that you that you cannot accidentally continue using it<br>If you continue using memory after it has been freed, you may corrupt data in another part of your program, or make the program crash. <br> **Example** <br> A working example including error checking and freeing.
```c
#include <stdio.h>
#include <stdlib.h>


int main(){
    int *ptr;
    ptr = malloc(sizeof(*ptr));
    // Allocate memory for one integer

    // If memory cannot be allocated, print a message and end the main() function
    if (ptr == NULL){
            printf("Unable to allocate memory");
            return 1; // Exit the program with an error code
    }
    // Set the value of the integer
    *ptr = 20;

    // Print the integer value_type
    printf("Integer value: %d\n", *ptr);

    // Free allocated memory
    free(ptr);

    // Set the pointer to NULL to prevent it from being accidentally used
    ptr = NULL;
}
```
```text
Integer value: 20
```
## Memory leaks
A memory leak happens when dynanmic memory is allocated but never freed.<br>If a memory leak happens in loop or in a function that is called frequently it could take up too much memory and cause the computer to slow down.<br>There a risk of a memory leak if a pointer to dyanmic memory is lost before the memory is lost before the memory can be freed.This can happen accidentally, so it is important to be careful and keep track of pointers to dynamic memory.<br>Here are some examples of how a pointer to dyanmic memory may be lost.<br> **Example**<br>The pointer is overwritten
```c
int x = 5;
int *ptr;
ptr = calloc(2, sizeof(*ptr));
ptr = &x;
```
int this example, after the pointer is changed to point at x, the point at x, the memory allocated by calloc() can no longer be accessed.
```c
ptr = calloc(2, sizeof(*ptr));
# ptr -> [0][0]
# ptr points to the memory from calloc()

ptr = &x;
# ptr -> x[5]
# Lost still reserved, but nothing points to it.
# Now ptr points to x. The memory from calloc() can never be freed.
```
**Example 2** <br> The pointer exists only inside a function.
```c
void myFunction(){
    int *ptr;
    ptr = malloc(sizeof(*ptr));
}
int main(){
    myFunction();
    printf("The fuction has ended");
    return 0;
}
```
In this example, the memory that was allocated inside of the function remains allocated after the function ends but it cannot be accessed anymore.<br>One way to prevent this problem is to free the memory before the function ends.
```text
Whie myFunction() runs
ptr -> [?]
ptr points to the memory from malloc()
After myFunction() has ended
[?]
    lost: still reserved, but nothing points to it.
ptr was a local variable, so it is removed when the functions ends. The memory is not.
```
**Example 3**<br>The pointer gets lost when rallocation fails.
```c
int *ptr;
ptr = malloc(sizeof(*ptr));
ptr = realloc(ptr, 2*sizeof(*ptr));
```
If realloc() is unable to reallocate memory it will return a pointer to NULL and the original memory will remain reserved.<br>In this example, if realloc() fails then the NULL pointer is assigned to the ptr variable, overwriting the original memory address so that it cannot be accessed anymore
```text
ptr = maloc(sizeof(*ptr));
ptr -> [?]
ptr points to the memory from malloc()
ptr = realloc(ptr, 2*sizeof(*ptr));
ptr = NULL
    lost: still reserved, but nothing points to it
if realloc() fails, it returns NULL. NULL is stored in ptr, and the address of the original memory is gone.
```
To avoid this, store the result of realloc() in second pointer first, and check it for NULL, like in the Reallocate Memory chapter.<br>

**Summary**<br>
In summary, when managing memory in C, use best practices.

- Remember to check for errors (NULL return values) to find out if memory allocation was successful or not.
- Prevent memory leaks - Always remember to free memory that is no longer used, or else the the program might underperform or even worse, crash if it runs out of memory.
- Set the pointer to NULL after freeing memory so that you cannot accidentally continue using it.

*Tip:* You will learn more about NULL in our NULL chapter.
# **C structures and Dynamic memory**
## Structures and Dynamic memory
You can also use dynamic memory with structures.<br>
This is useful when you don't know how many structs you'll need in advance, or want to save memory by only allocating what's necessarry (e.g, in a car dealership program where the number of car is not fixed).
## Allocating Memory for a struct
You can use the malloc() function to allocate memory for a struct pointer.<br>
**Example**
```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

struct Car{
    char brand[50];
    int year;
};
int main(){
    // Allocate memory for one Car struct
    struct Car *ptr = malloc(sizeof(struct Car));

    // Check if allocation was successful
    if (ptr == NULL){
        printf("Memory allocation failed.\n");
        return 1;  // Exit the program with an error code
    }

    // Set values
    strcpy(ptr -> brand, "Honda");
    ptr -> year = 2022;

    // Print values
    printf("Brand: %s\n", ptr->brand);
    printf("Year: %d\n", ptr->year);

    // Free memory
    free(ptr);

    return 0;
}
```
**Example Explained** <br>
- malloc() allocates memory for one struct
- strcpy() is used to copy a string into the brand field.
- We use -> to access members through the pointer
- free() is used at the end to release the memory

**Note:** malloc() allocates uninitialized memory.The content will be undefined until you assign values. If you want memory initialized to zero, you can use calloc()
## Using Arrays of Structs
You can also allocate memory for multiple structs at once, like an Array <br> **Example: Allocate memory for 3 cars**
```c
# include <stdio.h>
# include <stdlib.h>
# include <string.h>
struct Car {
    char brand[50];
    int year;
};

int main(){
    struct Car *cars = malloc(3 * sizeof(struct Car));

    if (cars = NULL){
        printf("Memory allocation failed.\n");
        return 1; // Exit the program with an error code
    }
    // Fill the data
    strcpy(car[0].brand, "Ford");
    cars[0].year = 2025;

    strcpy(cars[1].brand, "BMW");
    cars[1].year = 2018;

    strcpy(cars[2].brand, "Volvo");
    cars[2].year = 2023;

    // Print the data
    for (int i = 0; i < 3; i++>){
        printf("%s - %d\n", cars[i].brand, cars[i].year);
    }

    free(cars);
    return 0;
}
```
## Growing Arrays Later with realloc()
If you need more elements later, you can resize your dynamic array with realloc(). This may move the block to a new pointer. Always store the result in temporary pointer first to avoid losing the original memory if reallocation fails.<br> **Example:** <br> Expand an array of structs
```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

struct Car {
    char brand[50];
    int year;
};
int main(){
    int count = 2;
    struct Car *cars = malloc(count * sizeof(struct Car));
    if (cars == NULL){
        printf("Initial allocation failed.\n");\
        return 1;
    }

    // Initialize first 2 cars
    strcpy(cars[0].brand, "Toyota");  cars[0].year = 2010;
    strcpy(cars[1].brand, "Audi"); cars[1].year = 2019;

    // Need one more car -> grow to 3
    int newCount = 3;
    struct Car *tmp = realloc(cars, newCount * sizeof(Struct Car));
    if (tmp == NULL){
        // 'car' is still valid here; free it to avoid a leak
        free(cars);
        printf("Reallocation failed.\n");
        return 1;
    }
    cars = tmp; // use the reallocate block

    // Intialize the new element at index 2
    strcpy(cars[2].brand, "Kia");
    cars[2].year = 2022;

    // Print all cars
    for (int i = 0; i < newCount; i++){
        printf("%s - %d\n", cars[i].brand, cars[i].year);
    }

    free(cars);
    return 0;
}
```
**Note:** New space added by realloc() ia uninitiliazed. Be sure to initilize newly added elements(e.g, strcpy(cars[2].brand, "Kia"); cars[2].year = 2022;) before using them.
# **C Memory Mangement Example**
## Real-Life Memory Management Example
To demonstrate a practical of dynamic memory, we created a program that can make a list of any length.<br>Regular arrays in C have a fixed length and cannot be changed, but with dynamic memory we can create a list as long as we like: <br> **Example**
```c
struct list {
    int *data; // Points to the  memory where the list items are stored 
    int numItems; // Indicates how many items are currently in the list
    int size; // Indicates how many items fit in the allocated
};
void addToolList(struct list *mylist, int item);
int main(){
    struct list mylist;
    int amount;
    int i;

    // Create a list and start with enough space for 10 items
    myList.numItems = 0;
    myList.size = 10;
    myList.data = malloc(myList.size * sizeof(int));

    // Find out if memory allocation was successful
    if (myList.data == NULL){
        printf("Memory allocation failed")
        return 1;  // Exit the program with an error code
    }
    // Add any number of items to the list specified by the amount variable
    amount = 44;
    for (i = 0; i < amount; i++){
        addToList(&mylist, i + 1);
    }

    // Display the contents of the list
    for (j = 0; j < myList.numItems; j++){
        printf("%d ", myList.data[j]);
    }

    // Free the memory when it is no longer needed
    free(myList.data);
    myList.data = NULL;

    return 0;
}
// This function adds an item to a list
void addToList(struct list *myList, int item){
    // If the list is full then resize the memory to fit 10 more items
    if (myList -> numItems == myList -> size){
        int newSize = myList -> size + 10;

        // Use a temporary pointer so we don't lose the original on failure
        int *tmp = realloc(myList -> data, newSize * sizeof(int));
        if (tmp == NULL){
            printf("Memory resize failed\n")
            return; // Leave the list unchanged
        }
        // Only update fields after a successful reallocation
        myList -> data = tmp;
        myList -> size = newSize;
    }
    // Add the item to the end of the list
    myList -> data[myList -> numItems] = item;
    myList -> mumItems;
}
```
**Pointers to structures:** This example has a pointer to the structure *myList*. Because we are using a pointer to the structure instead of the structure itself, we use the arrow syntax (->) to access the structures members.<br>**Example**<br>The example has three parts:

- A structure list that contains a list's data (myList is a variable of this structure)
- The main() function with the program in it.
- A function addToList() which adds an item to the list

**The list structure**<br>The list structure contains all of the information about the list, including its contents. It has three members.

- **data** - a pointer to the dynamic memory which contains the contents of the list
- **numItems** - Indicates the number of items that list has
- **size** - Indicates how many items can fit in the allocated memory.

We use a structure so that we can easily pass all of this information into a function.<br>
**The main() function**<br>
The main() function starts by initializing the list with space for 10 items
```c
// Create a list and start with enough space for 10 items.
myList.numItems = 0;
myList.size = 10;
myList.data = malloc(myList.size * sizeof(int));
```
myList.numItems is set to 0 because the list starts off empty.<br>myList.size keeps track of how much memory is reserved. We set it to 10 because we will reserve enough for 10 items.<br>We then allocate the memory and strore a pointer to it in myList.data<br>
Then we include error checking to find out if memory allocation was successful:
```c
// Find out if memory allocation was successful
if (myList.data == NULL){
    printf("Memory allocation failed");
    return 1; // Exit the program with an error
}
```
If everything is fine, a loop adds 44 items to the list using the addToList() function
```c
// Add any number of items to the list specified by the amount variable
amount = 44;
for ( i = 0; i < amount; i++){
    addToList(&myList, i + 1);
}
```
In the code above, &myList is a pointer to the list and i + 1 is a number that we want to add to the list. We chose i + 1 so that the list would start at 1 instead of 0. You can choose any number to add to the list.<br>After all of the items have been added to the list, the next loop prints the contents of the list.
```c
// Display the contents of the list
for (j = 0; j < myList.numItems; j++){
    printf("%d ", myList.data[j]);
}
```
When we finish printing the list we free the memory to prevent memory leaks.
```c
// Free the memory when it is no longer needed
free(myList.data);
myList.data = NULL;
```
**The addToList() function**
Our addToList() function adds an item to the list. It takes two parameters.
```c
void addToList(struct list *myList, int item);
```
* A pointer to the list.
* The value to be added to the list

The function first checks if the list is full by comparing the number of items in the list to the size(capacity). If the list is full, it tries to grow the memory to fit 10 more items. We use a temporary pointer with realloc so we don't lose the original block if the resize fails. We only update data and size after a successful resize.
```c
// If the list is full then resize the memory to fit 10 more items
if (myList -> numItems == myList -> size){
    int newSize = myList -> size * 10;

    // Use a temp pointer so we don't lose the original on failure
    int *tmp = realloc(myList -> data, newSize * sizeof(Int));
    if (tmp == NULL){
        printf("Memory resize failed\n");
        return; // Leave the list unchanged
    }

    // Only update fields after a successfull reallocation
    myList -> data = tmp;
    myList -> size = newSize;
}
```
Finally, the function adds, the item to the end of the list. The index at myList -> numItems is always at the end of the list because it increases by 1 each time is added.
```c
// Add the item to the end of the list
myList -> data[myList -> numItems] = item;
myList -> numItems++;
```
This is how the list grows while the 44 items are added:
```text
[][][][][][][][][][]
numItems is 0 and size is 10: there is room for 10 items
[][][][][][][][][][]
numItems is 10, the same as size, so the list is full.
item 11
[][][][][][][][][][]
[][][][][][][][][][]
[][][][][][][][][][]
[][][][][][][][][][]
[][][][][][][][][][]
numItems is 44 and size is 50. The memory grew 4 times and 6 places are not used yet.
```
## Why do we reserve 10 items at a time?
Optimiizing is a balancing act between memory and performance. Even though we may be allocating some memory that we are no using, reallocating memory too frequently can be ineffcient. There is a balance between allocating too much memory and allocating memory too frequently.<br>We choose the number 10 for this example, but it depends on how much data you expect and how often it changes. For example, if we know beforehand that we are going to have exactly 44 items then we can allocate memory for exactly 44 items and only allocate it once.
# **C Memory Mistakes**
## Common Memory Mistakes
In the previous chapters, you learned how to allocate, use and free memory. C gives you a lot of control over memory, but it does not check if you use it correctly.<br>
Memory mistakes are some of the most common bugs in C. The compiler usually does not warm you, and the program may even seem to work. But later, it can print wrong values, or suddenly crash.<br>In C, this is called undefined behavior. the result cannot be predicted, and it can be differently every time you run the program<br>In this chapter, you will learn the most common memory mistakes, and how to avoid them.
## Writing Outside an Array
An array has a fixed size. If an array has 3 elements, the indexes are 0, 1 and 2. C does not stop you if you use index 3, so the program writes to memory that does not belong to the array:
```c
int numbers[3];
int i;

for (i = 0; i <= 3; i++){
    numbers[i] = i * 10; // numbers[3] is outside the array
    }
```
This is called a buffer overflow. It can change the value of the other variables or crash the program.<br>The fix: make sure the index stays inside the array. Use i < 3, not i <= 3:
**Example** <br>
```c
int numbers[3];
int i;

for (i = 0; i < 3; i++){
    numbers[i] = i * 10;
}

for (i = 0; i < 3; i++){
    printf("%d\n", numbers[i]);
}
```
The same can happen with strings. "Christopher" needs 12 characters( 11 letters and the \0), so id does not fit in a string of 5:
```c
char name[5];
strcpy(name, "Christopher");
```
Make sure the string is big enough for all the characters and the \0:
```c
char name[20];
strcpy(name, "Christopher);
``` 
## Using Memory After free()
After you memory, it no longer belongs to your program. The pointer still holds the old address, but the memory may already be used for something else:
```c
int *ptr = malloc(sizeof(*ptr));
*ptr = 20;

free(ptr);
printf("%d\n", *ptr);
```
A pointer that points to memory that is no longer valid is called a dangling pointer.<br>
The fix: set the pointer to NULL after free(), like you learned in the Deallocate Memory chapter.Then you can check if the pointer is NULLL before you use it.<br>**Example** <br>
```c
int *ptr = malloc(sizeof(*ptr));
*ptr = 20;
printf("%d\n", *ptr);

free(ptr);
ptr = NULL;

if (ptr != NULL){
    printf("%d\n", *ptr);
} else {
    printf("The memory is freed\n");
}
```
## Returning the Address of a local Variable
A local variable only exists while its function runs. When the function ends, the variable is removed, so its address is no longer valid
```c
int *getNumber(){
    int number = 10;
    return &number; // number is removed when the function ends
}
```
The pointer that getNumber() returns is a dangling pointer.<br>The fix: if you need the memory after the function ends, allocate it with malloc(). Remember to free it when you are done:
```c
int *getNumber(){
    int *ptr = malloc(sizeof(*ptr));
    if (ptr != NULL){
        *ptr = 10;
    }
    return ptr;
}
int main() {
    int *number = getNumber();

    if (number != NULL){
        printf("%d\n", *number);
        free(number);
    }
    return 0;
}
```
*Tip:* If you only need the value, return the value itself(int instead of int*)
## Freeing Memory Twice
Calling free() two lines on the same memory can crash the program
```c
int *ptr = malloc(sizeof(*ptr));

free(ptr);
free(ptr); //The memory is already freed
```
The fix: set the pointer to NULL after free(). Calling free() with NULL does nothing so the second call is safe
```c
int *ptr = malloc(sizeof(*ptr));

free(ptr);
ptr = NULL;

free(ptr); // Safe: free(NULL) does nothing
printf("The program is still running\n");
```
## Summary
| Mistake | How to avoid it |
| --- | --- |
| Writing outside an array(buffer overflow) | Make sure the index is between 0 and the size minus 1, and that strings have room for the \0 |
| Using memory after free() | Set the pointer to NULL after free (), and check for NULL before you use it. |
| Returning the address of a local variable | Use malloc(), or return the value itself |
| Freeing memory twice | Set the pointer to NULL after free() |
| Forgetting to free memory (memory leak) | Free memory when you no longer need it. |
