# Overview
[How it all comes together to produce an output]

# Algorithms
## A*
Lorem ipsum
## DFS
Lorem ipsum
## Combo
Lorem ipsum
# Optimisations
## Detect Duplicate Schedules
Two schedules which are thought to be copies of one another are not traversed. This is done by first sorting the schedules processors so that the output is standard. Hash Codes can then be utilised to ensure that only the sorted processors are used to identify a schedule. When used alongside hashsets, this makes for quick and easy identification of previously visited nodes.

## Anticipate Duplicate schedules
Within the state generation method, generate states, duplicate schedules are anticipated for a given state. To do so, the processors within a state are recorded to ensure the same vertex is not scheduled onto the same processor. This ensures the final sorted processor schedule is not dupicated.

## Stack utilisation
Schedules are placed into the stack as soon as they are generated. This ensures that a valid route although not optimal is found as fast as possible.
By using this stack, we can quickly prune incomplete branches which cannot match the current optimal solution, saving on memory space.

Schedule generator
A greedy algorithm is utilised to create a schedule. 
For every node which is able to be traversed (all previous dependencies are fulfilled), it is scheduled onto each processor within the schedule.
This allows for a more efficient bound of the search space. Our cost estimate, cost to the bottom level provide us with an underestimate of a schedules cost. This allows us to ignore any partial schedule that has a cost estimate equal to or greater than the known cost. By utilising this, we can greatly reduced the size of out stack.

# Parallelization
Lorem ipsum

# Visualization
Lorem ipsum