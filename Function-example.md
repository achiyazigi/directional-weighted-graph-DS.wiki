###  graph initialization:
`directed_weighted_graph g = new DWGraph_DS();`

### adding a node to the graph:
`g.addNode(node_data n);`

_noting will append if the node is already exists._

### connecting two nodes in the graph:
`g.connect(5, 10, 7.5);` 

_in case one of the keys is not exist in the graph (5 or 10), Noting will append._

_if the edge is already exist, the edge value will be update._

### getting the edge edge value:
`double value = g.getEdge(5, 10);`

_in case of not existed keys or edge, (-1) will return_

### has edge:
`boolean b = g.hasEdge(5,10);`

### to get the number of edges in the graph:
`int e = g.edgeSize();`

### get node by key:
`node_info n = g.getNode(5);`

_in case of not existed key in the graph, null will return._

### get a collection of all the nodes in g:
`Collection<node_info> collec = g.getV();`


### get a collection of the node neighbors:
`Collection<node_info> collec = g.getV(node key);`

### all the changes in the graph are stored in the MC that can be reached by:
`int changes = g.getMC();`