* Represents a Directed (positive) Weighted Graph Theory Algorithms

### Methods

* **shortest_path**- This method run over all the nodes connected between from src to dest (-->) and all their neighbors
     and changing the tags of the nodes according to this calculation:

     my tag = my neighbor's smallest tag+the edge between me and my neighbor.

     The calculation using PriorityQueue to find the lowest weight neighbor.

     Then turn the graph over and run it again from the end to the beginning to find the list

     Returns the shortest path list consider edge's weight.

* **connected_component**- This method starts at the first node in the graph, changes his tag to 0 than move all over his neighbors
     and changes their tags to 0 and so on till the last node in the graph and add them to a list.

     Then the method resets all the nodes tag and turns all the edges in the graph using redirect function.

     And run again from the same node, changing all his neighbors tag to 0 and so on and add them to another list.

     Finally we loop through the lists, the binding component will consist of the nodes in both lists.

* **connected_components**- Call a function for each nod in the graph, and return a list of lists that each list represents a different binding element.

### Dijkstra

We used this alghoritem for shortest_path. in this method we will mark all the nodes as unvisited and we will mark the weight of every node as infinity. we will create a PriorityQueue that will be give Priority base on the smallest weight. We will go over the neighbors and then the neighbors' neighbors and so on .. for a node we did not visit, we will put him in the PriorityQueue and change his tag to 0 (means that we already visit him). The algorithm ends when the PriorityQueue is empty. 

### GraphAlgo Methods:

|Name  | Description |
|--|--|
| get_graph|Return the directed graph on which the algorithm works on. |
| load_from_json|Loads a graph from a json file. |
| save_to_json|Saves the graph in JSON format to a file.|
| shortest_path|Returns the shortest path from node id1 to node id2 using [Dijkstra's Algorithm](https://en.wikipedia.org/wiki/Dijkstra%27s_algorithm). |
| connected_component|Finds the Strongly Connected Component(SCC) that node id1 is a part of. |
| connected_components|Finds all the Strongly Connected Component(SCC) in the graph.  |
| plot_graph|Drawing the graph using [matplot.lib](https://matplotlib.org/). |