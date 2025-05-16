

### What is the general DMC-BrainMap data organization?
Do use your own data in DMC-BrainMap, you need to format them in a specific way illustrated here:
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
So, in DMC-BrainMap, data is hierarchically organized in folders where the base unit is data from one animal identified by an `animal_id`. The general organization of all files is `animal_id` --> `*type of data*` --> `channel` --> `data per image`. The file names in different channels are the same, so images e.g. in the `green` and `dapi` channel have the same name. 

### What is the DMC-BrainMap naming convention?
Do map e.g. segmentation data to an image and the registration results of this image, we have a established a naming convention that devides the name of an image or data file into two components: a `base string` and a `suffix`. The `base strings` are listes in the `image_names.csv` file and are used by DMC-BrainMap to perform aforementioned mapping operations as they are the same across different datasets/images derived from the same image. The `suffix` in turn, characterizes the type of data (is it a stitched image, or segmentation data etc.).  
As an example, assumming we have this dataset:

```
animal_id-001
│
└───rgb
│   │
│   └───dapi
│   |    │   animal_id-001_001_RGB.tiff
│   |    │   animal_id-001_002_RGB.tiff
|   │    |   animal_id-001_003_RGB.tiff
│   |    │   animal_id-001_004_RGB.tiff
│   |    │   ...
│   │   
│   └───green
│       │   animal_id-001_001_RGB.tiff
│       │   animal_id-001_002_RGB.tiff
│       │   animal_id-001_003_RGB.tiff
│       │   animal_id-001_004_RGB.tiff
│       │   ...
|
└───segmentation
│   │
|   └───cells
|          |
│          └───dapi
│          |    │   animal_id-001_001_RGB_cells.csv
│          |    │   animal_id-001_002_RGB_cells.csv
|          │    |   animal_id-001_003_RGB_cells.csv
│          |    │   animal_id-001_004_RGB_cells.csv
│          |    │   ...
│          │   
│          └───green
│               │   animal_id-001_001_RGB_cells.csv
│               │   animal_id-001_002_RGB_cells.csv
│               │   animal_id-001_003_RGB_cells.csv
│               │   animal_id-001_004_RGB_cells.csv
│               │   ...
│   
```

Our `base_strings` that allow to map data are:
```
animal_id-001_001
animal_id-001_002
animal_id-001_003
animal_id-001_004
```

while the `suffix` `_RGB.tiff` mark the files as RGB images and `_RGB_cells.csv` as segmentation data of cells from the RGB images of the corresponding images identified by the respective `base_string`.


### What is bregma?

colors in dmc brainmap

comma-separated lists