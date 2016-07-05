Welcome to IRob's C++ course!
This wiki will contain all the information on the weakly tasks.
The first week's tasklist is meant to be a survey if some basics needs to be clarified. According to this, do the tasks you feel confident about, and read a little bit into where you don't. We will talk about possible solutions in the lab.

# One main function codes
Write a program which contains only one file: main.cpp 
This file contains only one function:

    int main (int argc, char *argv[]) { /* body */ }

Using the input parameters write a simple function which takes the edges of a cube or a brick. If there's onlly one parameter it's a cube, if there's 3 it's a brick. 
* Calculate the surface and volume of these 3D shapes.
* Handle if the input has the wrong number of parameters or if it's a wrong input (not only letters, but numbers etc.)
* To make it simple only positive integers are accepted as correct input
* Build it using command line

_References:_
* On the main function: http://en.cppreference.com/w/cpp/language/main_function
* On how to convert strings into numbers: http://www.cplusplus.com/reference/sstream/stringstream/

# Separating functions
Ok, so that was nasty... right? 
Let's modify this code by separating some functions. We're still only working in the one main function, but now we declare  few functions to organize our code. There are two ways of doing this: You can declare the function first and explain it in the file somewhere else, or you can explain it right there. 
* Try using both solutions. 
* What happens if you declare and implement the function after the main()? 
* What are the advantages?
* This time the program should not exit after the first calculation but restart and ask for new parameters
* We still use command line to build our program

_Notes: If you don't really know which functions should be separated, here are some ideas:_
* Separate the string to int conversion.
* Separate the surface and the volume calculation
* Separate the exit or run again choice

# Object oriented programming
Let's make this thing a reusable product. To achieve this you need to create an object which does the work. And the main function should only just contain the function calls to this object. I won't give many hints on how to do this, only requirements:
* Separate declarations from implementation (e.g.: use .hpp and .cpp files)
* For the make system use cmake (https://cmake.org)

_Notes: If you had never used cmake before, check out the cmake tutorials first: https://cmake.org/cmake-tutorial/_

