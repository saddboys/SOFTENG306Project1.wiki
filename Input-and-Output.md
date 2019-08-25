## Input
For input parsing, we used Paypal’s GraphParser library. This allowed us to parse the input files of the correct format easily into our graph objects. This library is used within the DotParser class, which contains the parseGraph method. This method sets up the Graph object which contains all the Edge and Vertex information required to run the algorithm.  

## Output
As the algorithm runs, it updates the Vertex objects with best times/processors. Once an output is desired, the Vertex class contains a method, toStringSolution(), which converts the vertex objects to a correct output string line. The Edge and Graph classes contain similar methods for the exact same purpose (but these are just toString()).  

These methods are called by the OutputCreator class, which handles putting the strings together in an output file of the correct format. It runs through all of the edges and vertices of the graph and calls these methods to create the string.