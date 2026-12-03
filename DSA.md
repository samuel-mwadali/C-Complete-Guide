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
