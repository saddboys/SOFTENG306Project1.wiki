# Overview
[How it all comes together to produce an output]

# Background research.
Some background research was conducted in to how to approach the problem the project entailed. Despite looking far and wide for research relating to this topic, the only resources we could find related to this task scheduling was the “Task Scheduling for Parallel Systems” by Oliver Sinnen. Here, the same properties such as the cost to bottom level discussed in class were found to be explained in more formal terms. 

# Heuristics 
## Cost to bottom level
This heuristics was one both found in our research and covered in class. This would be the most optimal cost for the schedule, excluding edge costs. This allowed us to quickly and easily find states within our priority queue which were sub-optimal and prune them as required.

## Current cost
This heuristic was one which we used in the initial stages of the project, using the current cost of the schedule without preempting the optimal cost. This meant that each schedule would have to be more complete compared to using the cost to bottom level heuristic. Because of this reason, it was ultimately slower and made us consider the cost to bottom level as the best way forward.

# Algorithms
## A*
A Star was one of the avenues which we explored to gain a perspective on its efficiency and relevance to this project. A priority queue, which prioritized level over cost to bottom level was used to order the lists, and decide on the next state to level. Sacrificing memory usage for speed, we thought this was a good candidate for our final implementation. However, problems were soon found with parallelisation, with the max heap implementation found within java complicating concurrent access and ultimately how fast the algorithm could function. Furthermore, a priority queue is reordered every time an element is removed or added. This added to the overhead of our application and although theoretically faster than DFS, we found that this was not the case.

## DFS
The algorithm that we had decided to go with is DFS. Our algorithm went through the possibilities, layer by layer. The algorithm generated the next possible states and stored them in a stack. Then the algorithm popped the state at the top of the stack and then explored its next possibilities. Through doing this, the algorithm was able to return the most optimal schedule. When determining the optimal schedule, we not only considered the cost of each state but also considered another heuristic, the cost to the bottom level of each vertex. The additional heuristic allows the algorithm to figure out the location of the optimal schedule quicker, which results in the algorithm having to go through fewer states and hence be quicker.  
  
Our implementation of DFS differs from the traditional version of DFS. Instead of going to the greatest depths of the tree and storing the states it goes through in a stack, we stored all the possible following states in the stack. We had implemented both versions of DFS. From implementing the traditional DFS and the one we currently use, we found that it was harder to optimize the traditional one. Being able to view and stack all the possibilities in the stack made it easier for the algorithm to decide whether if it is a good idea to explore those possibilities.

# Optimisations
## Detecting duplicate schedules
Two schedules which are thought to be copies of one another are not traversed. This is done by first sorting the schedules processors so that the output is standardised and unique. Hash codes can then be utilised to ensure that only the sorted processors are used to identify a schedule. When used alongside hashsets, this makes for quick and easy identification of previously visited nodes.

## Anticipating duplicate schedules
Within the state generation method, generate states, duplicate schedules are anticipated for a given state. To do so, the processors within a state are recorded to ensure the same vertex is not scheduled onto the same processor. This ensures the resultant schedule is not duplicated multiple times.

## Stack utilisation
Schedules are placed into the stack as soon as they are generated. This ensures that a valid route although not optimal is found as fast as possible.
By using this stack, we can quickly prune incomplete branches which cannot match the current optimal solution, saving both time and memory.

Schedule generator
A greedy algorithm is utilised to create a schedule. 
For every node which is able to be traversed (all previous dependencies are fulfilled), it is scheduled onto each processor within the schedule.
This allows for a more efficient bound of the search space. Our cost estimate, cost to the bottom level provide us with an underestimate of a schedules cost. This allows us to ignore any partial schedule that has a cost estimate equal to or greater than the known cost. By utilising this, we can greatly reduced the size of out stack.

# Parallelization
The DFS algorithm was modified to enable multiple threads to concurrently access the stack, get there state at the top of the stack, generate the possibilities, update the stack and prune as required.

# Visualisation
Visualisation is done using JavaFX.