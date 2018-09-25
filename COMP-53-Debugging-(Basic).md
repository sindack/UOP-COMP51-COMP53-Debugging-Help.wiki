# Getting Started
To get started, download the latest version of the repo here: [UOP-COMP51-COMP53-Debugging-Help-master](https://github.com/sindack/UOP-COMP51-COMP53-Debugging-Help/archive/master.zip).

The project can be found at 

    /UOP-COMP51-COMP53-Debugging-Help/COMP53/basic/

Open the .vcxproj file to open the project.

# About the Project
Here is the basic flow of the program:
> 1. The program will create an integer array filled with random numbers.
> 2. The integer array will be converted into a linked list of integers.
> 3. The result of the linked list and array will be printed out.
> 4. The program will compare the contents of the array and linked list to check if both are equal.

However, when first running the program, the contents of the array and linked list will not be equal. It is our job to fix the program so that they are the same!

# Utilizing Breakpoints for Better Understanding
To better understand the program, let's add a breakpoint on line 31.

> line 31 breakpoint image coming soon

When we run the program (`F5`), the program will stop at line 31. Visual Studio will also provide us with a generous amount of information about our currently running process. For now, let's take a look at some of the variables in the program.

> variables image coming soon

Take note of the value of variable `arr`.

Next, advance the program 1 line by clicking on `Step Over` or `F10`. This will run the line

    fillArray(arr, ARRAY_LENGTH);    // Fill array with random numbers.

Notice how the value of variable `arr` gets updated with a list of random numbers!

> arr updated image coming soon

Now let's observe the value of variable `list`.  Advance the program 1 line by clicking on `Step Over` or `F10` to run the line

    list = arrayToLinkedList(arr, ARRAY_LENGTH);    // Convert array to linked list.
 
We can see that `list` was updated; however, we cannot see all of the values yet. Expand the value of `list` by clicking on the right arrow next to the value.

> expanding list variable image coming soon

The sub-variables `value` and `next` appear within `list`. The variable `value` looks correct; it is equal to the first item of `arr`. However, we start running into trouble when we expand the value of `next`.

> expand value of next image coming soon

It looks like Visual Studio is having trouble displaying the sub-values of `next`, since it is having trouble reading the values from memory. This actually means that the variable `next` is equivalent to `NULL`. But we're expecting it to be the next list item with the value of the 2nd array index! Maybe there's something wrong in the `arrayToLinkedList()` function...

> work in progress, rest of guide coming soon