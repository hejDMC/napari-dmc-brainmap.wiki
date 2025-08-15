# Varmt välkomna till DMC-BrainMap Wiki!

Welcome to the Wiki of the DMC-BrainMap napari plugin!  

This Wiki serves a double purpose of providing new users with a tutorial introducing the key concepts of DMC-BrainMap as well as serving as a reference book for more experienced users. We also started to collect [frequently asked questions (FAQs)](https://github.com/hejDMC/napari-dmc-brainmap/wiki/Frequently-asked-questions-(FAQs)), so check out this section too.  

## TL;DR
You've installed DMC-BrainMap and want to directly dive in and use your own data, please keep in mind:
- DMC-BrainMap requires single-channel 16-bit .tif/.tiff images to work (in principle 8-bit also work)
- DMC-BrainMap requires that your data is organized by animals in separate folders (you can pool data later down the lane)
- DMC-BrainMap uses 5 channel labels (`dapi`, `green`, `n3`, `cy3`, `cy5`) corresponding to blue, green, orange, red and far red channels. *However, these are only labels, you can assign them as you please. Hence, you can use DMC-BrainMap also for non-fluorescence data given you converted your images to single-channel 16-bit .tif/.tiff images*. Please contact us if you need to use more than 5 channels.
- It is essential that you structure your data in the following way (hierarchical organization, same name for images in different channels, channel labels are selected by you), **otherwise DMC-BrainMap won't work**:
```
animal_id-001
│
└───stitched
│   │
│   └───dapi
│   |    │   animal_id-001_001.tiff
│   |    │   animal_id-001_002.tiff
|   │    |   animal_id-001_003.tiff
│   |    │   animal_id-001_004.tiff
│   |    │   ...
│   │   
│   └───green
│       │   animal_id-001_001.tiff
│       │   animal_id-001_002.tiff
│       │   animal_id-001_003.tiff
│       │   animal_id-001_004.tiff
│       │   ...
│   
animal_id-2
│   ...
```



## Wiki content
You can find information on the following topics in this wiki:  
0. [How to install napari and DMC-BrainMap](https://github.com/hejDMC/napari-dmc-brainmap/wiki/0.-Installing-DMC%E2%80%90BrainMap)
1. [How do download the tutorial data](https://github.com/hejDMC/napari-dmc-brainmap/wiki/1.-Downloading-tutorial-data)
2. [How to create the params.json file and why you need to do it](https://github.com/hejDMC/napari-dmc-brainmap/wiki/2.-Creating-a-params.json-file)
3. [How to perform stitching and padding of images](https://github.com/hejDMC/napari-dmc-brainmap/wiki/3.-Padding-(or-stitching)-images)
4. [How to perform the preprocessing of stitched images and how to organize your own data to work in DMC-BrainMap](https://github.com/hejDMC/napari-dmc-brainmap/wiki/4.-Preprocessing-of-images)
5. [How to register images to a reference atlas](https://github.com/hejDMC/napari-dmc-brainmap/wiki/5.-Image-registration-using-SHARPy%E2%80%90track)
6. [How to segment anatomical objects (cells/injection sites/axonal densities/probes/etc.)](https://github.com/hejDMC/napari-dmc-brainmap/wiki/6.-Segmentation-of-anatomical-objects)
7. [How to create a results file](https://github.com/hejDMC/napari-dmc-brainmap/wiki/7.-Creating-a-results-file)
8. [How to visualize your data](https://github.com/hejDMC/napari-dmc-brainmap/wiki/8.-Visualizing-data-with-DMC%E2%80%90BrainMap)
9. [How to format your spatial transcriptomics data for DMC-BrainMap and how do use it](https://github.com/hejDMC/napari-dmc-brainmap/wiki/9.-Using-spatial-transcriptomics-data-with-DMC%E2%80%90BrainMap)
10. [Visualizing .swc (single neuron morphology) data using DMC-BrainMap](https://github.com/hejDMC/napari-dmc-brainmap/wiki/10.-Visualizing-.swc-data-using-DMC%E2%80%90BrainMap)