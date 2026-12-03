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