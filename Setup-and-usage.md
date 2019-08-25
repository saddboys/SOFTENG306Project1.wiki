# Setup
To use this program, either download the finished jar-file available [here](https://github.com/saddboys/SOFTENG306Project1/releases/tag/v1.0), or clone the project to you system using git. 

## Jar file
1. Open the command line and navigate to the source folder of the downloaded jar file
2. Use the following command to start the program:
    - ```java -jar <jar file>.jar <INPUT.dot> <NUMBER OF PROCESSORS> <OPTIONAL ARGS>```

## Clone with git
1. Clone the project to your system
2. Use `javac` to compile the application to a jar file
3. Use `java` and the aforementioned commands to start the programme 

# Usage
When launching the program, you need to provide some arguments.
To display a help message, input the following **single** parameter:

- `-h`: Displays a help message

To generate an output from the program, the following arguments are mandatory:
- `INPUT`:  Relative input .dot file path that should be processed 
- `NUMBER OF PROCESSORS`: How many processors to compute for

These arguments are optional:
- `-v`: Visualises the output. Flag argument, i.e. presence means `true` 
- `-p` <int>:  Determines the number of cores used for execution. Needs positive `int` value to work
- `-o` <file name>:  Name the output file. Needs `String` value to work

## Obs
An output file will always be created. The default location is in the source root and the default name `INPUT`-output.dot.
If you want the output visualized, the `-v` flag argument has to be present.