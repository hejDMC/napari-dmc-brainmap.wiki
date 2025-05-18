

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

### What are comma-separated lists?
By hovering over the tooltips or browsing through the tutorial, you might have already discovered that DMC-BrainMap asks you to enter multiple items as a *comma-separated list*. Here it is important, that you don't use spaces between the items and make sure that the list doesn't end with a comma, but with the name of the last item. It should look like this: `item1,item2,item3` etc.



### What is bregma?

In DMC-BrainMap, we currently use [bregma](https://en.wikipedia.org/wiki/Bregma) as a common reference point for stating coordinates for plotting. Our reasoning was that it is more convenient for users to enter e.g. 2.0 mm anterior of bregma as a AP coordinate than calculating for oneself the index of the corresponding plate in the reference atlas space. If you are using non-rodent species (or a model organism were using bregma is not common), please contact us and we will try to find a solution :slightly_smiling_face: !  
We currently only have explicitly stated bregma for the following atlases (otherwise the center coordinates from the AP/ML axis and DV=0) is used:
```
    bregma_dict = {
        "allen_mouse_10um": [540, 0, 570],  # AP, DV, ML
        "whs_sd_rat_39um": [371, 72, 266],  # AP, DV, ML
        "azba_zfish_4um": [360, 0, 335]  # AP, DV, ML
    }
```

### How are colors used in DMC-BrainMap?
For visualizing your data, you need colors (surprise!). In DMC-BrainMap, you can either (i) select from existing [colors](https://matplotlib.org/stable/gallery/color/named_colors.html) or [colormaps](https://matplotlib.org/stable/users/explain/colors/colormaps.html) or (ii) provide custom colors as hex code or create your own colormap.
#### Specifying existing colors and colormaps
For using existing colors/colormaps, these rules apply:
- **specify colors** as *comma-separated list* (no spaces), e.g. `red,blue,green`
- if less colors than items to color are provided, random colors will be added
- if more colors than items are provided, the last items in the list will be ignored
- if you need to specify more items than the number of default colors in python (142), [xkcd colors](https://xkcd.com/color/rgb/) are used for adding random colors
- **for specifying colormaps**, add a `c:` in front of the name to indicate you want to use a color map, e.g. `c:Reds`

#### Use custom color/create new colormaps
- using **custom colors** follows the rules above, used insert the hex code instead of the color name, e.g. `#e50000,#0343df,#15b01a`  

To create your own color map:
- **linear colormap**: enter the names of the first and last color separated by a `-`: `color1-color2`, e.g. `lightgray-red` will create a linear color map from lightgray to red
- **divering colormap around white**: to create a divering colormap were the center is white, enter two colors separated by `:`: `color1:color2`, e.g. `blue:red` will create a divering colormap from blue to red, were white is the center
- **divering colormap with custom center color**: to create a divering colormap were the center is a custom color, enter three colors separated by `:`: `color1:color2:color3`, e.g. `blue:red:green` will create a divering colormap from blue to green, were red is the center

*A tip for using divering colormaps: specify the vmin,vmax values symmetrically around 0, e.g. `vmin=-1` and `vmax=1` to have 0 at the center of your colormap.*

