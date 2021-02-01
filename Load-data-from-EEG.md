The different supported EEG file formats by EEGraph. The importing methods used are from [MNE](https://github.com/mne-tools/mne-python) library. 

##### File format | Extension
* Brainvision | .vhdr
* Neuroscan CNT  | .cnt
* European data format | .edf
* Biosemi data format | .bdf
* General data format | .gdf
* EGI simple binary | .egi
* EGI MFF format | .mff
* eXimia | .nxe
***

       G.load_data(path, exclude = [None])

**Parameters:**

*  `path`: **Required** | _str_

    Path to the EEG file. 

*  `exclude`: **Optional** - Default = [None] | _list_ of _str_

    Channel names from the EGG to be excluded from the analysis.

    
***
**Example:**

       G = eegraph.Graph()
       G.load_data(path= "espasmo1.edf", exclude = ['EEG TAntI1-TAntI', 'EEG TAntD1-TAntD', 'EEG EKG1-EKG2'])`