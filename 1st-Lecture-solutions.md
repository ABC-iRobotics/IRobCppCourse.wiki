Solutions for the first weeks problems:

# One function code
    #include <vector>
    #include <string>
    int main(int argc, char* argv[])
    {
     std::vector<int> oldalak;
     // for(int i(1); i < argc; ++i)
     int i=1; 
     while(i < argc){
      std::string strLoc = argv[i];
      std::istringstream str( strLoc );
      int szam;
      str >> szam;
      if( (str.rdstate() & std::ifstream::failbit ) != 0){
       std::cerr << "Fail at input sequence, returning\n";
       return 1;
      }
      oldalak.push_back(szam);
      ++i;
      }
      if( i != 2 || i != 4){
       std::cerr << "wrong number of sides\n";
       return 1;
      }
      //szamolasok ide
      int eredmeny = terfogatszamolas( oldalak );
      std::cout << "The result is: " << eredmeny << std::endl;
      return 0;
     }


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
