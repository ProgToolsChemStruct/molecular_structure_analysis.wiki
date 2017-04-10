## Input Requirements ##

In order for the GOAT program to function properly, the only requirement necesssary at this time is that the inputfile is a Gaussian09-derived [vibrational frequencies](http://gaussian.com/freq/) computational output file.

## Compiling GOAT ##

The main chemistry_structure_shit directory contains a ready-made Makefile that, assuming the user's system of-choice has the `make` utility, may simply be accessed by cloning the repository and going 

`> make main` 

(note: _Cygwin_ users may need to install the `make` utility as it is not a default-download package)  

The executable file will be compiled and created under the name _Main_ and will then be available for executing alongside your desired input file (see above **Input Reirements**).

Please note that the default compiler noted in the Makefile is g++.  This may be changed to suit the user's needs by using a text-editor to change the code  
``````CC = g++``````  

within the _Makefile_.  In the absence of the `make` utility, the user may compile the .cpp files individually before creating the executable.  Code for such an action is provided below:

> g++ -c main.cpp

> g++ -c extraction.cpp

> g++ -c center_of_mass.cpp

> g++ main.o extraction.o center_of_mass.o  

