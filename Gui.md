![](https://github.com/spyroy/mtg2/blob/master/images/download.png) **GUI DESCRIPTION**

## GUI - aka Graphical User Interface, enable us for preforming actions in GUI window:

### File
1. init from textFile: import file from your pc into the window, the graph will automatically be shown in the window.
2. Save as textFile: After changes made in graph, you can save it into textfile, and reload it if wanted.
3. new graph: Creating new graph and represent empty graph on the screen.

### Algorithms
1. Find shortest Path: The program's goal is to show shortest path between two nodes (source and destination)
2. shortest path distance: According to Diaxtra algorithm, this function returns the shortest path distance (double number), -1 otherwise.
3. Traveling Salesman Problem(TSP): This function checks if there is a valid route between nodes (=targets), not neccessary in the optimal way . It's important for the user to know that this problem is unsolved yet!
4. isConnected? : The program checks if a graph is connected. Note: If the graph is empty, it's connected!.

### Structures
1. add node: The user need to insert key for the node, and double click on the screen for placing it.
If the key is already exists, nothing will happen.
2. remove node: The user need to insert key for the node, and the programs checks if the key exists and remove it if so.
3. connect nodes: Connecting between two valid keys in the graph.
