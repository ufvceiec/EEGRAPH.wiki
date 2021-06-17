Visualize a specific graph.
 

       G.visualize(graph, name)

**Parameters:**

*  `graph`: **Required** | _NetworkX graph-like object_

    NetworkX graph to visualize. 

*  `name`: **Required** | _str_

    String with the name of the output generated file. 

 **Returns:**

*  `plot`: _html_ 

    Output html file with the corresponding plot.  

    
***
**Example:**

       G = eegraph.Graph()
       G.load_data(path= "eeg_sample_1.edf", exclude = ['EEG TAntI1-TAntI', 'EEG TAntD1-TAntD', 'EEG EKG1-EKG2'])`
       graphs, _ = G.modelate(window_size = 2, connectivity = 'pearson_correlation')
       G.visualize(graphs[0], 'graph_1')