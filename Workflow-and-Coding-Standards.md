# Git
## Branches
We follow the Git Feature Branch Workflow on Git. This basically means the each feature or fix should be implemented on a new branch, branches shouldn't be too broad in their field and code should not be pushed directly to master.
 
Most branches have been archived and can be viewed by navigating to "Switch branches/tags" and viewing the archived branch by looking at the tag archive/<branch-name>
## Commit Messages
Commit messages should be informative and explain what has been done in a short coherent way, and, if necessary, also mention why it has been done. The message should be written in imperative, and if linked to an issue the issue should be tagged. 
# Code
## Comments
Java-doc comments should be used to explain overall functionality of classes and functions where it’s not trivial. 

Inline comments should provide useful information about specific statements or blocks of code. They should be Capitalized and have a space before the first character. 
## Function and Class names
Function names are written in dromedaryCase and the name should explain what the function does. Class names are written in CamelCase.
## Testing
Tests are named as “test” followed by the functionality they test, i.e. `test<Functionality being tested>`. 
Example: testCalculationOfBottomLevel
Input files for testing are `.dot` files. They should be placed in the `data` directory and be named according to this format: `Nodes_<number of nodes in graph>_<One or two word description of graph>.dot`
Example: `Nodes_7_SeriesParallel.dot`

