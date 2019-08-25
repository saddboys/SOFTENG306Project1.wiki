# Welcome to the SOFTENG306 Project1 wiki!  

| Github username | University user name |
|---|---|
| daltonlim | Dalton Lim (dlim779) | 
| magnusrand | Magnus Rand (cran263) |
| raghavgarg32 | Raghav Garg (rgar969) |
| sabatr | Brian Nguyen (bugn877) |
| saddboys | Chuyang Chen (cche381) |

## Roadmap:
1. Start Visualisation.
2. Implement DFS function and integrate with A*
3. Create multithreaded code - This requires everyone knowing exactly what the code is doing
3. Future optimisations

## Changelog:
  
24/7/2019:   
- Added Gradle to the project.  
  
25/7/2019: 
- Added graph making capabilities using objects, including vertices and edges.   
- Added a file parser which is able to read input files of the correct format.  
  
26/7/2019:   
- Refactored the existing objects to be less static.  
  
27/7/2019:  
- Implemented toString capability for all existing objects.  
  
29/7/2019:  
- Included the planning documents within the GitHub.  

30/7/2019: 
- Added better implementation of file input parser.  

31/7/2019:  
- Changed file input parser to use the Paypal dot parser.  

01/8/2019: 
- Started implementing the A* algorithm.  
- Implemented the DFS algorithm for calculating bottom levels of vertices.  
- Created a few test cases for unit testing of methods, namely the Bottom Level algorithm.  
- Added method implementations to State class.  
- Added file output parser.  

02/8/2019: 
- Added Processor class which calculates correct outputs.

03/8/2019: 
- Beginning stages of visualisation. 
- Determining what to display for visualisation.

09/8/2019:
- Created basic visualisation

13/08/2019:
- Added working CLI-parser with error checking
- Added simple interface for program

14/08/2019:
- Work on parallelization starts
- Work on improved combination algorithm of A* and DFS starts

# Code Information
## Output
As the algorithm runs, it updates the Vertex objects with best times/processors. Once an output is desired, the Vertex class contains a method, toStringSolution(), which converts the vertex objects to a correct output string line. The Edge and Graph classes contain similar methods for the exact same purpose (but these are just toString()).  

These methods are called by the OutputCreator class, which handles putting the strings together in an output file of the correct format. It runs through all of the edges and vertices of the graph and calls these methods to create the string.