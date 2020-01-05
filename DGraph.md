This class represent a directional weighted graph. The graph has vertices and edges.
Each vertex has a uniqe key.
Each edge has source vertex and destination vertex.

## Variables
HashMap <Integer, HashMap<Integer, edge_data>> edgeMap - represent the edges.
HashMap <Integer, node_data> nodeMap - represnt the vertices.
int McCounter - represnt the changes in the graph.
int edgeCounter - represnt the number of edges in the graph.

## Functions
### getNode(int key)
gets the key of the vertex and return the node that represnt it.
### getEdge(int src, int dest)
gets the source and the destination of an edge and return the edge.
### addNode(node_data n)
gets nude and add it to the graph.
### connect(int src, int dest, double w)
gets dource, destination and weight and create new edge.
### getV()
return all the verices.
### getE(int node_id)
return all the edges that connected to specific node.
### removeNode(int key)
gets key and remove the node it belongs to and all the edges that r connected to it.
### removeEdge(int src, int dest)
gets source and destination and delete the edge.
### nodeSize()
return the number of nodes in the graph.
### edgeSize()
return the number of edges in the graph.
### getMC()
return the number of changes in the graph.
