# **C Data Structures and Algorithms**
## What is DSA?
DSA stands for Data Structures and Algorithms
- A data structure is a way to store and organize data
- An algorithm is a set of steps used to solve and organize data.

Think of a kitchen
- Data structures are like shelves and drawers. They help you organize things.
- Algorithms are like recipes. They tell you what to do, step by step

In programming, data structures and algorithms, work together. Data structures help you organize data, while algorithms help you work with it.
## Data structures and algorithms
You already know one **data structure:** an array<br>
An array stores multiple values in a single variable in a specific order.<br>The loop below is an **algorithm.** It finds the highest value in the array.<br> **Example** Find the highest score
```c
#include <stdio.h>
int main(){
    int scores[] = {72, 61, 95, 98};
    int length = sizeof(scores) / sizeof(scores[0]);
    int highest = scores[0];

    for (int i = 1; i < length; i++){
        if (scores[i] > highest){
            highest = scores[i];
        }
    }
    printf("Highest score: %d\n", highest);
    return;
}
```
```text
highest score: 95
```
Here is how the algorithm works:
- Start with first score as the highest
- Check the next score. If it is higher, update the highest score.
- Repeat untiol all scores have been checked

That's an algorithm: a set of steps to solve a problem. And you just used one!
### Why Learn DSA?
- Faster programs - Learn how to make your code run faster and more efficiently
- Better problem - Learn how to choose the right solution for different problems
- Job interviews - Many programming interviews include questions about data structures and algorithms.
- Understand how things work - Languages like Python and Java have ready made data structures. By building them yourself in C, you learn how they work behind the scenes.
### Why DSA in C?
Many programming languages have built in data structures that are ready to use.<br>In C, you need to build many of them yourself, using things you already know.
- Structures(struct) - to keep a value and a pointer together
- Pointers - to connect one item to the next
- malloc() and free() - to create and remove items while program runs

This takes a little more about work. But it is also the best way to really understand how data structures work.
### What you will learn
Each chapter introduces something new with simple explanations and real-life examples to help you understand how it works.<br>
| Chapter | The idea | Real-Life Example |
| :--- | :--- | :--- |
| Searching | Find a value in your data | Finding a word in a dictionary |
| Sorting | Put values in order | Lining people up from shortest to tallest |
| Stacks | The last item in is the first item out | A stack of plates |
| Queues | The first item in is the first item out | People waiting in a line |
| Linked Lists | Items connected with pointers | Train cars hooked together |
| Trees | Items arranged in levels, like branches. | Folders on a computer |
| Hash Tables | Find a value in one step, using a simple rule. | Going sttraight to your own locker |
| Big 0 | Measure how fast algorithm is | Counting steps instead of seconds |
##  Before you start
The DSA chapters use these C topics.
* Arrays
* Pointers
* Functions
* Recursion
* Callback Functions
* Structures
* Memory Management
* NULL
* Macros

# **DSA Searching**
## Linear Search
Let's play a game. A friend picks a secret number 1 to 100. You guess, and your friend says "higher" or "lower".<br>What is the smartest first guess?
<br>Linear search is the simplest way to find a value.Check each item, one by one, from the start. Stop when you find the value, or when you each reach the end.<br>It is like looking for your keys by checking every pocket, one after another.<br>Here is a linear search in C, where we search for the value 7.

```c
#include <stdio.h>

// Returns the index of the value, or -1 if it is not found
int linearSearch(int arr[], int length, int value){
    for (int i = 0; i < length; i++>){
        if (arr[i] == value){
            return i;
        }
    }
}
int main(){
    int numbers[] = {4, 9, 2, 7, 5, 8};
    int length = sizeof(numbers) / sizeof(numbers[0]);

    int index = linearSearch(numbers, length, 7);

    if (index != -1){
        printf("Found 7 at index %d\n", index);
    } else {
        printf("7 was not found\n");
    }
    return 0;
}
```
## Binary Search
Binary search is much faster, but it only works on a sorted array. Here is how it works.
* Look at the item in the middle
* If it is the value you want, you are done!
* If the value you want is bigger, search only the right half. If it is smaller, search only the left half
* Repeat with the half that is left.

Here is binary search in C. It prints every item it checks
```c
#include <stdio.h>

// Returns the index of the value, or -1 if it is not found
int binarySearch(int arr[], int length, int value){
    int low = 0;
    int high = length - 1;

    while (low <= high){
        int middle = (low + high) / 2;
        printf("Checking index %d (value %d))\n", middle, arr[middle]);

        if (arr[middle] == value){
            return middle; // Found it 
        } else if (arr[middle] < value){
            low = middle + 1; // Search the right half
        } else {
            high = middle - 1; // Search the left half
        }
    }
    return -1; // Not found
}
int main(){
    int numbers[] = {2, 5, 8, 12, 16, 23, 38, 56, 72, 91};
    int length = sizeof(numbers) / sizeof(numbers[0]);

    int index = binarySearch(numbers, length, 23);

    if (index != -1){
        printf("Found 23 at index %d\n", index);
    } else {
        printf("23 was not found\n")
    }
    return 0;
}
```
```text
```
## Example Explained
- low and high mark the part of the array we still search. At the start, that is the whole array.
- middle is the index in the middle of that part.
- if the middle value is too small, we move low past the middle. If it is too big, we move high before the middle.
- when low becomes bigger than high, there is nothing left to search, so the value is not in the array.
## Linear Search vs Binary Search
How many checks does each need in the worst case?

| Number of items | Linear Search | Binary Search |
| :--- | :--- | :--- |
| 10 | 10 checks | 4 checks |
| 100 | 100 checks | 7 checks |
| 1000 | 1000 checks | 10 checks |
| 1000000 | 1000000 checks | 20 checks |

Binary search is amazingly fast.Even with million items, it needs only 20 checks!<br>And now the answer to the guessing game: the smartest first guess is 50, right in the middle. Then keep guessing the middle of what is left.That is binary search, and you will always find the number in 7 guesses or fewer.<br>*Tip:* Which one should you use? If the data is not sorted, or the array is small, use linear search. If the data is sorted and large, use binary search.
## Summary
- *Linear search* checks every item, one by one. It works on any array.
- *Binary search* checks the middle item and throws away half of the items at every step.
- Binary search is much faster, but the array must be sorted.

Binary search needs sorted data. So how do you sort an array?
# **DSA Sorting**
## What is Sorting
Imagine lining up a group of people from shortest to tallest.Look at two people standing next to each other. If they are in the wrong order, they swap places.<br>Do this again and again, and soon the whole line is in order. Congratulations.You just did a bubble sort!<br>Sorting means putting values in order, for example from smallest to largest.<br>Sorted data is easier to read and much faster to search. Remember: binary search only works on sorted data!
## Bubble Sort
Bubble sort is one of the simplest sorting algorithms.

- Compare the first two values. If the first one is bigger, swap them.
- Move one step to the right, and compare the next values. Keep going to the end of the array.
- Now the biggest value has "bubbled up" to the end. It is in right place.
- Repeat for the rest of the array.

One trip through the array is called a pass.<br> The program below prints the array after every pass, so you can watch it get sorted:
```c
#include <stdio.h>
void printArray(int arr[], int length){
    for (int i = 0; i < length; i++){
        printf("%d ", arr[i]);
    }
    printf("\n");
}
int main(){
    int numbers[] = {5, 3, 8, 1, 4};
    int length = sizeof(numbers) / sizeof(numbers[0]);

    printf("Start: ");
    printf(numbers, length);

    for (int i = 0;i < length - 1; i++){
        // Compare each pair of neighbours
        for (int j = 0; j < length - 1; j++){
            if (numbers[j] > numbers[j + 1]){
                // Swap them
                int temp = numbers[j];
                numbers[j] = numbers[j + 1];
                numbers[j + 1] = temp;
            }
        }
        print("Pass %d: " i + 1);
        printArray(numbers, length);
    }
    return 0;
}
```
**Example Explained**
- The outer loop(i) runs one pass at a time.
- The inner loop(j) compares each pair of neighbours, and swaps them if they are in the wrong order.
- To swap two values, we need a third variable, temp, to hold one value for a moment.
- After each pass, one more value is its final place at the end. That is why the inner loop stops at length - 1 - i
## Make it faster: Stop early
Look at the result above again. The array was already sorted after Pass 3, but Pass 4 still ran.<br>Here is a smart trick: if a whole pass makes no swaps, the array is sorted, and we can stop. A variable called swapped remembers if a swap happened.<br> **Example**
```c
#include <stdio.h>
void printArray(int arr[i], int length){
    for (int i = 0; i < length; i++){
        printf("%d ", arr[i]);
    }
    printf("\n");
}
int main(){
    int numbers[] = {1, 2, 4, 3, 5};
    int length = sizeof(numbers) / sizeof(numbers[0]);

    for (int i = 0; i < lentgth - 1; i++){
        int swapped = 0; // No swaps yet in this pass

        for (int j = 0; j < length - 1 - i; j++){
            if (numbers[j] > numbers[j + 1]){
                int temp = numbers[j];
                numbers[j] = numbers[j + 1];
                numbers[j + 1] = temp;
                swapped = 1
            }
        }
        printf("Pass &d: ", i + 1);
        printArray(numbers, length);
        
        if (swapped == 0){
            printf("No swaps, so the array is sorted. Stop!\n");
            break;
        }

    }
    return 0;
}
```
This array was almost sorted, so we stopped after 2 passes instead of 4.
## Sort the easy way: qsort()
Bubble sort is great for learning, but it is slow for large arrays. In real programs, use the qsort() function from stdlib.h> It is fast and it is already written for you!<br>You need to give qsort() a small callback function that compares two values.<br>
**Example**
```c
#include <stdio.h>
#include <stdlib.h>

// Tells qsort() how to compare two numbers
int compare(const void *a, const void*b){
    return (*(int*)a - *(int*)b);
}
int main(){
    int numbers[] = {64, 25, 12, 22, 11};
    int length = sizeof(numbers) / sizeof(numbers[0]);

    qsort(numbers, length, sizeof(int), compare)

    for (int i = 0; i < length; i++){
        printf("%d ", numbers[i]);
    }
    printf("%d ", numbers[i]);

    return 0;
}
```
**Example Explained**
- qsort() needs four things the array, the number of items, the size of one item, and the compare function
- *(int*)a turns the general pointer a into an int pointer, and reads the number it points to
- The compares function returns a negative number if a should come first, a positive number if b should come first, and 0 if they are equal.

*Tip:* To sort from largest to smallest, swap a and b in the compare function: return (*(int*)b - *(int*)a);<br>qsort() usually uses a fast algorithm called Quick Sort.
## Summary
- Sorting puts values in order.Sorted data is easier to read and faster to search.
- Bubble sort compares neighbours and swaps them if they are in the wrong order
- If a pass makes no swaps, the array is sorted, and bubble sort can stop early
- In real programs, use qsort(). It is fast and ready to use.

So far, you have searched and sorted arrays. Now it is time to build your own data structures, starting with the stadk.

---
# **C DSA Stacks
## What is a Stack?
Think of a stack of plates. You put a new plate on the top. When you need a plate, you take the one on the top.<br>The last plate you put on is the first plate you take off. The is exactly how a stack works in programming.<br>A stack is a data structure where you add and remove items at the same end the top.<br>The last item you add is the first item you remove. This rule is called LIFO(last in, First Out)<br>You use stacks every day, maybe withour knowing it
- The undo button in a text editor removes your last change first.
- The back button in a web browser goes to the page you visited last.
- C itself uses a stack to remember which function to return to when a function call ends.
## Stack Operations
A stack has a few basic operations
| Operations | What it does |
| :--- | :--- |
| push | Adds an item to the top |
| pop | Removes the item from the top |
| peek | Looks at the top item, without removing it |
| isEmpty | Checks if the stack has no items |

```c
#include <stdio.h>
int main(){
    int stack[5];
    int top = -1; //-1 means the stack is empty

    // Push 10, 20 and 30
    top++;
    stack[top] = 10;
    top++;
    stack[top] = 20;
    top++;
    stack[top] =30;

    printf("Top item: %d\n", stack[top]);

    // Pop the item
    printf("Popped: %d\n", stack[top]);
    top--;

    printf("Top item now: %d\n", stack[top]);

    return 0;
}
```
Did you notice? Pop does not erase the number 30. It only moves top down. The value is still in the array, but is no longer part of the stack.
## Stack functions
Writing top++ again and again gets messy. It is better to put each operation in its own function<br>In the example below

- #define MAX 5 gives the number 5 a name, so the size is easy to change
- stack and top are created outside main(), so all the functions can use them.
```c
#include <stdio.h>
#define MAX 3

int stack[MAX];
int top = -1;

void push(int value){
    if (top == MAX - 1){
        printf("Overflow! Cannot push %d", value);
        return;
    }
    top++;
    stack[top] = value;
    printf("Pushed %d\n", value);
}
int top(){
    if (top == -1){
        printf("Underflow! The stack is empty\n");
        return value;
    }
    int value = stack[top];
    top--;
    printf("Popped %d\n", value);
    return value;
}
int main(){
    push(1);
    push(2);
    push(3);
    push(4); // The stack is full

    pop();
    pop();
    pop();
    pop(); // The stack is empty

    return 0;
}
```
## Real-life Example: Reverse a word
A stack gives items in reverse order. That makes it perfect for reversing things!<br>Push every letter of a word onto the stack. Then pop them all off again
```c
#include <stdio.h>
#include <string.h>
int main(){
    char word[] = "HELLO";
    int length = strlen(word);
    char stack[20];
    int top = -1;

    // Push every letter
    for (int i = 0; i < length; i++){
        top++;
        stack[top] = word[i];
    }
    // Pop every letter
    printf("Reversed: ");
    while (top != -1){
        printf("%c", stack[top]);
        top--;
    }
    printf("\n");
    return 0;
}
```
*Tip:* Try your name! change "HELLO" to any word with fewer than 20 letters.
## Summary
- A store adds and removes items at the top Last In, First Out(LIFO)
- push adds an item, pop removes an item, and peek looks at the top item.
- You can build a stack with an array and a top index.
- Always check for overflow (full stack) and underflow (empty stack)

A stack always takes the newest item. What if you want the oldest item instead? Then you need a queue.
# **C DSA Queues**
## What is a Queue?
Think of people waiting in a line at a shop. New people join at the back. The person at the front is served first.<br>Nobody can skip ahead.That is exactly how a queue works in programming.<br>
A queue is a data structrue where you add items at the back(the rear) and remove items from the front.
The first item you add is first item you remove. This rule is called FIFO(First in First out)<br>
Queues are used whenever things must wait their turn
- A pointer prints document in they were sent.
- The letter you type on a keyboard are handled in the order you typed them.
- In many games, players take turns in fixed order.
## Queue Operations
A queue has a few basic operations

| Operation | What it does |
| :--- | :--- |
| enqueue | Adds an item all the rear |
| dequeue | Removes the item at the front |
| peek | Looks at the front, without removing it |
| isEmpty | Checks if the queue has no items |
## Create a Queue with an array
Like a stack a queue can be built with an array. But a queue needs two index variables
- front - the index of the first item(the next one to leave)
- rear - the index of the last item(the one that joined last)
```c
#include <stdio.h>
int main(){
    int queue[5]
    int front = 0; // index of the first item
    int rear = -1 // index of the last item

    // Enqueue 10, 20 and 30 (add at the rear)
    rear++;
    queue[rear] = 10;
    rear++;
    queue[rear] = 20;
    rear++
    queue[rear] = 30;

    // Dequeue (remove from the front)
    printf("Dequeued: %d\n", queue[front]);
    front++;

    printf("Front item now: %d\n", queue[front]);

    return 0;
}
```
Compare this with the stack, we added 10, 20, 30 in both cases. The stack gave us 30 first. The queue gives us 10 first.
## Reuse Empty Spots: The Circular Queue
The simple quue above has a problem. front and rear only move forward.<br>Imagine q queue with room for 5 items. You add 5 items, then remove 2. Now there are 2 free spots at the start of the array. But rear is already at the end, so you cannot add anything!<br>The fix: when an index reaches the end of the array, send it back to 0. Like the hand of a clock that goes from 12 back to 1.This is called a circular queue.<br>The modulus operatore(%) does this for us:
```c
rear = (rear + 1) % MAX;
```
With MAX set to 5, rear moves like this:
| rear | (rear + 1) % 5 |
| :--- | :--- |
| 0 | 1 |
| 1 | 2 |
| 2 | 3 |
| 3 | 4 |
| 4 | 0(back to the start) |
We also keep a count of the items, os we always know if the queue is full of empty:
```c
#include <stdio.h>
#define MAX 5

int queue[MAX];
int front = 0;
int rear = -1;
int count = 0; // Number of items in the queue

void enqueue(int value){
    if (count == MAX){
        printf("Queue is full!\n");
        return;
    }
    rear = (rear + 1) % MAX;
    queue[rear] = value;
    count++;
}
int dequeue(){
    if (count == 0){
        printf("Queue is empty!\n");
        return -1;
    }
    int value = queue[front];
    front = (front + 1) % MAX;
    count--;
    return value;
}
int peek(){
    if (count == ){
    printf("Queue is empty!\n");
    return -1;
    }
    return queue[front];
}
// Rwturns 1 (true) if the queue is empty
int isEmpty(){
    return count == 0;
}
int main(){
    enqueue(10);
    enqueue(20);
    enqueue(30);

    printf("Front item: %d\n", peek());

    // Dequeue items until the queue is empty
    while (!isEmpty()){
        printf("Dequeued: %d\n", dequeue());
    }
    return 0;
}
```
**Example Explained**
- enqueue() checks if the queue is full.If not, moves rear one step(wrapping around with %) and stores the value there.
- dequeue() checks if the queue is empty. If not, it takes the value at front and moves front one step.
- count goes up with every enqueue and down with every enqueue and down with every dequeue.

We added 10, 20, 30, and got them back as 10, 20, 30. First in, First out!
## Real-Life Example: Take Turns
Three players play a game. The player at the fron of the queue plays a turn, then goes to the back of the queue.<br>The queue only has room for 3 players, but the game can go on forever. The circular queue reuses the empty spot every time.
```c
#include <stdio.h>
#define MAX 3

int queue[MAX];
int front = 0;
int rear = -1;
int count = 0;

void enqueue(int value){
    if (count == MAX){
        printf("Queue is full!\n");
        return;
    }
    rear = (rear + 1) % MAX;
    queue[rear] = value;
    count++;
}
int dequeue(){
    if (count == 0){
        printf("Queue is empty!\n");
        return -1;
    }
    int value = queue[front];
    front = (front + 1) % MAX;
    count--;
    return value;
}
int main(){
    // Three players join the game
    enqueue(1);
    enqueue(2);
    enqueue(3);

    // Play 7 turns
    for (int turn = 1; turn <= 7; turn++){
        int player = dequeue(); // The player at the front plays
        printf("Turn  %d: Player %d\n", turn, player);
        enqueue(player); // Then goes to the back of the queue
    }
    return 0;
}
```
*Tip:* Add a fourth player! Change MAX to 4 and add enqueue(4);
## Summary
- A queue adds items at the rear and removes them from the front. First In, First Out(FIFO).
- enqueue adds an item, dequeue removes an item, and peek looks at the front item.
- You can build a queue with an array and two indexes: front and rear.
- A circular queue uses % to reuse empty spots in the array.

Our stacks and queues have fixed size(MAX). What if you do not know how many items you will need?A linked list can grow while the program runs.