* Represents a positive directional weighted graph.

### Methods

* **get_all_v**- Return a dictionary of all the nodes in the Graph.

* **all_out_edges_of_node**- Return a dictionary of all the nodes connected from node_id by going over all the neighbors of the same node using his map which represents his neighbors

* **all_in_edges_of_node**- Return a dictionary of all the nodes connected to (into) node_id by going through all the nodes in the graph and checking if the specific node is connected to them by checking if the specific node contains in their map which representing their list of neighbors.

### Main data structure

Dictionary{} - For each node their is a Dictionary which represents a collection of all his neighbors and a collection of edges between them.

### DiGraph Methods:
|Name  | Description |
|--|--|
| v_size |Returns the number of vertices in this graph |
| e_size|Returns the number of edges in this graph |
| get_all_v|Return a dictionary of all the nodes in the Graph (node_id:node_data)
| all_in_edges_of_node|Return a dictionary of all the nodes connected to (into) node_id |
| all_out_edges_of_node |Return a dictionary of all the nodes connected from node_id |
| get_mc| Returns a counter for every action performed on the graph
| add_edge|Adds an edge to the graph.  |
| add_node|Adds a node to the graph. |
| remove_node|Removes a node from the graph. |
| remove_edge|Removes an edge from the graph. |