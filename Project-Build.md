# Welcome to Project Build
<br />
This page represents our classes and Build. 
This is our build structure(UML)

![UML](https://user-images.githubusercontent.com/68643157/148661559-d13fbe89-6c9d-49f6-9218-e9352be7f973.png)
<br />

## Build Order:
<br />

1. **Gnode** - our nodes 
2. **Edge** - our edges
3. **Digraph** - our graph
4. **GraphAlgo** - graph algorithms
5. **Pokemon** - Pokemon object
6. **Agent** - Agent object
7. **GameFunc** - This class connects everything together and runs the main algorithm
8. **Ex4Main** - This class runs the code and connects it to the GUI.
9. **GUI** - This is the graphical user interface.

## Algorithm:
<br />

We chose to use a greedy algorithm with a marked flag. The way this works, we allocate an agent to a pokemon based on distance and speed, and then we mark that pokemon so no other agent can go to that pokemon. This algorithm runs at time complexity O(n^2)

 