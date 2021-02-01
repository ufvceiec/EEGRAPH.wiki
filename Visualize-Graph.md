Visualize a specific graph.
 

       G.visualize(graph)

**Parameters:**

*  `graph`: **Required** | _NetworkX graph-like object_

    NetworkX graph to visualize. 

    
***
**Example:**

       graphs, _ = G.modelate(window_size = 2, connectivity = 'pearson_correlation')
       G.visualize(graphs[0])