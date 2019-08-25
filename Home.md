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

20/08/2019
- Improve State hashcodes for better performance
- Improve visualisation of graph 
- Change continuous CLI back to normal CLI
- First parallelization implemented

23/08/2019
- Add timer tile to GUI
- Improve parallelization and DFS performance

25/08/2019
- Merge all features into one final package
- Clean up code and documentation
- Create final release
 
## Dependencies
    JUnit. Version: 4.12  
    Digraph Parser by Paypal. Version: 1.0  
    Graphstream. Version: 1.3  
    Graphstream JavaFX UI. Version: 2.0 Alpha
    Graphstream Core. Version: 2.0-alpha  
      
    Apache Commons CLI by Maven. Version: 1.4. Retrieved from 
    https://mvnrepository.com/artifact/commons-cli/commons-cli.  
      
    tilesfx by HanSolo. Version: 1.5.5. Retrieved from 
    https://mvnrepository.com/artifact/eu.hansolo/tilesfx.  
