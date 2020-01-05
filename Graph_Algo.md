This class represent algorithems that can be done on the graph.

## variables
DGraph graph - the graph the algorithmes are done on.

## functions
### constructor
### init(graph g)
gets a graph g and init the graph of the class with g.
### init(String file_name)
gets a java stream file on a graph and init the graph of this class with it.
### save(String file_name)
save a graph to a java stream file.
### isConnected()
return true if the graph is connected. flase otherwise.
### connectedCounter(node_data nd)
return the number of edges the connect to specific node.
### clearData()
set all the nodes weight to Double.MAX_VALUE
### shortestPathDist(int src, int dest)
return the weight of the shortest weight between two nodes.
### dijkstra (int src)
algorithem that set the nodes weight with the shortest way to get them.
### connectionTwoNodes (int src, int dest)
return true if two nodes are connected. false otherwise.
### shortestPath(int src, int dest)
return the nodes that r on the shortest path between two nodes.