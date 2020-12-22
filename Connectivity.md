Compute frequency and time-frequency domain connectivity measures. 
***
* **Cross Correlation**

       eegraph.connectivity.cross_correlation(path, window_size, exclude=[None], threshold=0.5)

    **Parameters:**
    *  `path`: **Required** | _str_

        Path to the EEG file. 

    *  `window_size`: **Required** | _int_ or _list_

        Desired window size, can be an _integer_, e.g.(2) or time intervals, e.g. [0,2]. 

    *  `exclude`: **Optional** - Default = [None] | _list_ of _str_

        Channel names from the EGG to be excluded from the analysis.

    *  `threshold`: **Optional** - Default = 0.5 | _float_

        Threshold used to determine if an edge exists within two channels from the connectivity value.

    **Returns:**

    *  `graphs`: _NetworkX graph-like object_

        NetworkX resulting graphs. 

***

* **Pearson Correlation**

       eegraph.connectivity.pearson_correlation(path, window_size, exclude=[None], threshold=0.7)

    **Parameters:**
    *  `path`: **Required** | _str_

        Path to the EEG file. 

    *  `window_size`: **Required** | _int_ or _list_

        Desired window size, can be an _integer_, e.g.(2) or time intervals, e.g. [0,2]. 

    *  `exclude`: **Optional** - Default = [None] | _list_ of _str_

        Channel names from the EGG to be excluded from the analysis.

    *  `threshold`: **Optional** - Default = 0.7 | _float_

        Threshold used to determine if an edge exists within two channels from the connectivity value.

    **Returns:**

    *  `graphs`: _NetworkX graph-like object_

        NetworkX resulting graphs. 

***
* **Squared Coherence**

       eegraph.connectivity.squared_coherence(path, window_size, bands, exclude=[None], threshold=0.65)

    **Parameters:**
    *  `path`: **Required** | _str_

        Path to the EEG file. 

    *  `window_size`: **Required** | _int_ or _list_

        Desired window size, can be an _integer_, e.g.(2) or time intervals, e.g. [0,2]. 

    *  `bands`: **Required** | _list_ of _str_

        Desired frequency bands to be used in the analysis, e.g. ['delta','theta','alpha','beta','gamma']. 

    *  `exclude`: **Optional** - Default = [None] | _list_ of _str_

        Channel names from the EGG to be excluded from the analysis.

    *  `threshold`: **Optional** - Default = 0.65 | _float_

        Threshold used to determine if an edge exists within two channels from the connectivity value.

    **Returns:**

    *  `graphs`: _NetworkX graph-like object_

        NetworkX resulting graphs. 
***
* **Imaginary part of Coherence**

       eegraph.connectivity.imag_coherence(path, window_size, bands, exclude=[None], threshold=0.4)

    **Parameters:**
    *  `path`: **Required** | _str_

        Path to the EEG file. 

    *  `window_size`: **Required** | _int_ or _list_

        Desired window size, can be an _integer_, e.g.(2) or time intervals, e.g. [0,2]. 

    *  `bands`: **Required** | _list_ of _str_

        Desired frequency bands to be used in the analysis, e.g. ['delta','theta','alpha','beta','gamma']. 

    *  `exclude`: **Optional** - Default = [None] | _list_ of _str_

        Channel names from the EGG to be excluded from the analysis.

    *  `threshold`: **Optional** - Default = 0.4 | _float_

        Threshold used to determine if an edge exists within two channels from the connectivity value.

    **Returns:**

    *  `graphs`: _NetworkX graph-like object_

        NetworkX resulting graphs. 

***
* **Corrected Cross Correlation**

       eegraph.connectivity.corr_cross_correlation(path, window_size, exclude=[None], threshold=0.3)

    **Parameters:**
    *  `path`: **Required** | _str_

        Path to the EEG file. 

    *  `window_size`: **Required** | _int_ or _list_

        Desired window size, can be an _integer_, e.g.(2) or time intervals, e.g. [0,2]. 

    *  `exclude`: **Optional** - Default = [None] | _list_ of _str_

        Channel names from the EGG to be excluded from the analysis.

    *  `threshold`: **Optional** - Default = 0.3 | _float_

        Threshold used to determine if an edge exists within two channels from the connectivity value.

    **Returns:**

    *  `graphs`: _NetworkX graph-like object_

        NetworkX resulting graphs. 

***

* **Weighted Phase Lag Index (WPLI)**

       eegraph.connectivity.wpli(path, window_size, bands, exclude=[None], threshold=0.45)

    **Parameters:**
    *  `path`: **Required** | _str_

        Path to the EEG file. 

    *  `window_size`: **Required** | _int_ or _list_

        Desired window size, can be an _integer_, e.g.(2) or time intervals, e.g. [0,2]. 

    *  `bands`: **Required** | _list_ of _str_

        Desired frequency bands to be used in the analysis, e.g. ['delta','theta','alpha','beta','gamma']. 

    *  `exclude`: **Optional** - Default = [None] | _list_ of _str_

        Channel names from the EGG to be excluded from the analysis.

    *  `threshold`: **Optional** - Default = 0.45 | _float_

        Threshold used to determine if an edge exists within two channels from the connectivity value.

    **Returns:**

    *  `graphs`: _NetworkX graph-like object_

        NetworkX resulting graphs. 

***

* **Phase Lag Index (PLI)**

       eegraph.connectivity.pli(path, window_size, bands, exclude=[None], threshold=0.1)

    **Parameters:**
    *  `path`: **Required** | _str_

        Path to the EEG file. 

    *  `window_size`: **Required** | _int_ or _list_

        Desired window size, can be an _integer_, e.g.(2) or time intervals, e.g. [0,2]. 

    *  `bands`: **Required** | _list_ of _str_

        Desired frequency bands to be used in the analysis, e.g. ['delta','theta','alpha','beta','gamma']. 

    *  `exclude`: **Optional** - Default = [None] | _list_ of _str_

        Channel names from the EGG to be excluded from the analysis.

    *  `threshold`: **Optional** - Default = 0.1 | _float_

        Threshold used to determine if an edge exists within two channels from the connectivity value.

    **Returns:**

    *  `graphs`: _NetworkX graph-like object_

        NetworkX resulting graphs. 

***

* **Phase Locking Value (PLV)**

       eegraph.connectivity.plv(path, window_size, bands, exclude=[None], threshold=0.8)

    **Parameters:**
    *  `path`: **Required** | _str_

        Path to the EEG file. 

    *  `window_size`: **Required** | _int_ or _list_

        Desired window size, can be an _integer_, e.g.(2) or time intervals, e.g. [0,2]. 

    *  `bands`: **Required** | _list_ of _str_

        Desired frequency bands to be used in the analysis, e.g. ['delta','theta','alpha','beta','gamma']. 

    *  `exclude`: **Optional** - Default = [None] | _list_ of _str_

        Channel names from the EGG to be excluded from the analysis.

    *  `threshold`: **Optional** - Default = 0.8 | _float_

        Threshold used to determine if an edge exists within two channels from the connectivity value.

    **Returns:**

    *  `graphs`: _NetworkX graph-like object_

        NetworkX resulting graphs. 

***

* **Directed Transfer Function (DTF)**

       eegraph.connectivity.dtf(path, window_size, bands, exclude=[None], threshold=0.3)

    **Parameters:**
    *  `path`: **Required** | _str_

        Path to the EEG file. 

    *  `window_size`: **Required** | _int_ or _list_

        Desired window size, can be an _integer_, e.g.(2) or time intervals, e.g. [0,2]. 

    *  `bands`: **Required** | _list_ of _str_

        Desired frequency bands to be used in the analysis, e.g. ['delta','theta','alpha','beta','gamma']. 

    *  `exclude`: **Optional** - Default = [None] | _list_ of _str_

        Channel names from the EGG to be excluded from the analysis.

    *  `threshold`: **Optional** - Default = 0.3 | _float_

        Threshold used to determine if an edge exists within two channels from the connectivity value.

    **Returns:**

    *  `graphs`: _NetworkX graph-like object_

        NetworkX resulting graphs. 

***

* **Power Spectrum**

       eegraph.connectivity.power_spectrum(path, window_size, bands, exclude=[None])

    **Parameters:**
    *  `path`: **Required** | _str_

        Path to the EEG file. 

    *  `window_size`: **Required** | _int_ or _list_

        Desired window size, can be an _integer_, e.g.(2) or time intervals, e.g. [0,2]. 

    *  `bands`: **Required** | _list_ of _str_

        Desired frequency bands to be used in the analysis, e.g. ['delta','theta','alpha','beta','gamma']. 

    *  `exclude`: **Optional** - Default = [None] | _list_ of _str_

        Channel names from the EGG to be excluded from the analysis.

    **Returns:**

    *  `graphs`: _NetworkX graph-like object_

        NetworkX resulting graphs. 

    Notes: Threshold is calculated to include the highest connectivity value channels (25%). 

***

* **Spectral Entropy**

       eegraph.connectivity.spectral_entropy(path, window_size, bands, exclude=[None])

    **Parameters:**
    *  `path`: **Required** | _str_

        Path to the EEG file. 

    *  `window_size`: **Required** | _int_ or _list_

        Desired window size, can be an _integer_, e.g.(2) or time intervals, e.g. [0,2]. 

    *  `bands`: **Required** | _list_ of _str_

        Desired frequency bands to be used in the analysis, e.g. ['delta','theta','alpha','beta','gamma']. 

    *  `exclude`: **Optional** - Default = [None] | _list_ of _str_

        Channel names from the EGG to be excluded from the analysis.

    **Returns:**

    *  `graphs`: _NetworkX graph-like object_

        NetworkX resulting graphs. 

    Notes: Threshold is calculated to include the highest connectivity value channels (25%).  

***

* **Shannon Entropy**

       eegraph.connectivity.shannon_entropy(path, window_size, exclude=[None])

    **Parameters:**
    *  `path`: **Required** | _str_

        Path to the EEG file. 

    *  `window_size`: **Required** | _int_ or _list_

        Desired window size, can be an _integer_, e.g.(2) or time intervals, e.g. [0,2]. 
 

    *  `exclude`: **Optional** - Default = [None] | _list_ of _str_

        Channel names from the EGG to be excluded from the analysis.

    **Returns:**

    *  `graphs`: _NetworkX graph-like object_

        NetworkX resulting graphs. 

    Notes: Threshold is calculated to include the highest connectivity value channels (25%).  