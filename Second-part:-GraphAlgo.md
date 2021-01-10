* Represents a Directed (positive) Weighted Graph Theory Algorithms

### Methods

* **shortest_path**- This method run over all the nodes connected between from src to dest (-->) and all their neighbors
     and changing the tags of the nodes according to this calculation:

     my tag = my neighbor's smallest tag+the edge between me and my neighbor.

     The calculation using PriorityQueue to find the lowest weight neighbor.

     Then turn the graph over and run it again from the end to the beginning to find the listץ

     Returns the shortest path list consider edge's weight.

* **connected_component**- This method starts at the first node in the graph, changes his tag to 0 than move all over his neighbors
     and changes their tags to 0 and so on till the last node in the graph and add them to a list.

     Then the method resets all the nodes tag and turns all the edges in the graph using redirect function.

     And run again from the same node, changing all his neighbors tag to 0 and so on and add them to another list.

     Finally we loop through the lists, the binding component will consist of the nodes in both lists.

* **connected_components**- Call a function for each nod in the graph, and return a list of lists that each list represents a different binding element.

### Main data structure

**Dictionary{}** - For each node their is a Dictionary which represents a collection of all his neighbors and a collection of edges between them.