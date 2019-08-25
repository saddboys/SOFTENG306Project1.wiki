# Visualisation

When using the ``` -v ``` tag, a visual interface is presented to the user. <br>
The following is shown on this interface: <br>
* The input graph represented as a tree structure
* The process graph which represents the optimal solution
* Branch statistics
* Time taken
* CPU and memory usage

Each of the above were chosen as they played a critical part in the project. <br>

We chose to use JavaFX for the main GUI development as we were most familiar with this. <br>
The interface was based on material design as we wanted a more modern look-and-feel. <br>
The colour scheme was inspired by the colour scheme of IntelliJ. <br>

Different libraries were considered for the visualisation. For example, GraphStream was considered to display the input file, however we felt like it did not give us much flexibility and freedom, so we decided not to use it. 
A key library used was tilesFX. This library allowed us to create aesthetic tiles which emphasised important data in the interface. 

The observer pattern was incorporated as it allowed the interface to receive data changes made by the algorithm. <br>
This allowed the interface to update in real time.

