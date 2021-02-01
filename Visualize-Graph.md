Visualize a specific graph.
 

       G.visualize(graph)

**Parameters:**

*  `graph`: **Required** | _NetworkX graph-like object_

    NetworkX graph to visualize. 

    
***
**Example:**

       G = eegraph.Graph()
       G.load_data(path= "espasmo1.edf", exclude = ['EEG TAntI1-TAntI', 'EEG TAntD1-TAntD', 'EEG EKG1-EKG2'])`
       graphs, _ = G.modelate(window_size = 2, connectivity = 'pearson_correlation')
       G.visualize(graphs[0])