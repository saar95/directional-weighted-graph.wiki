* Represents a positive directional weighted graph.

### Methods

* **get_all_v**- Return a dictionary of all the nodes in the Graph.

* **all_out_edges_of_node**- Return a dictionary of all the nodes connected from node_id by going over all the neighbors of the same node using his map which represents his neighbors

* **all_in_edges_of_node**- Return a dictionary of all the nodes connected to (into) node_id by going through all the nodes in the graph and checking if the specific node is connected to them by checking if the specific node contains in their map which representing their list of neighbors.

### Main data structure

**HashMap<Integer, HashMap<Integer, edge_data>>** - For each node their is a HashMap which represents a collection of all its neighbors and a collection of edges between them.