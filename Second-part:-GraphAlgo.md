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

### Dijkstra

Dijkstra - this method implements the Dijkstra algorithm . in this method we will mark all the nodes as unvisited (empty info = unvisited , info = "") and we will mark the weight of every node as infinity (Tag = Integer.MAX_VALUE) we will create a PriorityQueue that will be give Priority base on the smallest weight During the algorithm for every node we will saved 2 things his weight form the src node - this will be store in the Tag and from who he gets that weight - this will be store in the info (the key of the node) and when we first visit in some node (means his info is empty) we add him to the PriorityQueue . the algorithm ends when the PriorityQueue is empty . In the end of the algorithm each node will hold 2 things 1.the smallest weight from src node - will be store in the Tag. 2.from who he gets this weight - will be store in the Info. if the Info contains a number (the key from who he gets his weight its means he already have been visited).