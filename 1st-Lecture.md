Welcome to IRob's C++ course!
This wiki will contain all the information on the weakly tasks.

The first week's tasklist is meant to be a survey if some basics needs to be clarified. According to this, do the tasks you feel confident about, and read a little bit into where you don't. We will talk about possible solutions in the lab.

C++ is mostly cross platform, and it will probably work on any operating system. I test out the codes and references on Ubuntu 14.04 with a gcc compiler though, so it might worth it to stick with that for the time of the course.

# Background
Before we get going it's important that you know how C++ compilers work. If you are not comfortable with the words "Compiling" and "Linking" (in the C++ aspect of course) please check the following links.
+ http://www.cprogramming.com/compilingandlinking.html
+ http://edn.embarcadero.com/kr/article/29930
+ http://cs.ucsb.edu/~koc/cs32/docx/mem2.pdf

Command line compiler for Windows: http://www.mingw.org/

You can also use nmake from command line.

On these links you can also find information on static and dynamic linking. These are inmportant concepts. You'll find that syntax errors are the easiest to correct when linker problems can cause some serious hedaches. 

If you finished reading the material on the previous links, try to answer these questions.
+ How do we get from source code to executables? Where do the compiling and linking phases happen?
+ What is a static library? What is a dynamic library? (and what are the advantages of both?)

# One main function codes
Write a program which contains only one file: main.cpp 
This file contains only one function:

    int main (int argc, char *argv[]) { /* body */ }

Using the input parameters write a simple function which takes the edges of a cube or a brick. If there's onlly one parameter it's a cube, if there's 3 it's a brick. 
* Calculate the surface and volume of these 3D shapes.
* Handle if the input has the wrong number of parameters or if it's a wrong input (not only numbers, but letters etc.)
* To make it simple only positive integers are accepted as correct input
* Write the code in a command line editor. I suggest using Vim.   
* Build it using command line

_References:_
* On the main function: http://en.cppreference.com/w/cpp/language/main_function
* On how to convert strings into numbers: http://www.cplusplus.com/reference/sstream/stringstream/

_Notes: Once you get used to it vim is really fast. It is a great tool to quickly modify some lines in your code, and to write short scripts. All the linux distributions have Vi installed. Vi is the base system of vim. Vim has some nice features compared to Vi but the concepts and most of the commands are the same. If you have never used vim I suggest starting with just writing "vimtutor" into the command line. If you don't have vim installed just write "sudo apt-get install vim" into the command line._

# Separating functions
Ok, so that was nasty... right? 
Let's modify this code by separating some functions. We're still only working in the one main.cpp file, but now we declare  few functions to organize our code. There are two ways of doing this: You can declare the function first and explain it in the file somewhere else, or you can explain it right there. 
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
Let's make this thing a reusable product. To achieve this you need to create an object which does the work. The main function should only contain function calls to this object. I won't give many hints on how to do this, only requirements:
* Separate declarations from implementation (e.g.: use .hpp and .cpp files)
* Compile the code (all 3 files) into an executable.
* Create a static library from the object, and compile by linking the precompiled object.
* Create a dynamic library from the object, and compile by linking the precompiled object.

_Note: We are still using command line compiling, but if you finished with that task and are interested for more you can take a peek to the next lectures material by lloking at cmake (https://cmake.org and https://cmake.org/cmake-tutorial/)_

