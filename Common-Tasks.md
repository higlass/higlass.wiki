#### Overview

HiGlass (HG) is organized into multiple levels of display.

1. HiGlass Website: The website that you are currently looking at.
2. HiGlass App: The [page](http://higlass.io/app/) that contains a fullscreen view of HG.
3. HiGlass Container: The part of the website that shows the actual HG views and tracks.
4. View: A collection of tracks that share common axes. Views can be linked by zoom.
5. Track: A region which contains plotted data. This can range from lines, gene annotations and axes on 1D tracks to heatmaps and annotations on 2D tracks.
6. Series: A set of data which is plotted in a track. Multiple series can be displayed in a single track. Each series requires a track in order to be displayed. A track cannot exist without any series.
 
HiGlass Container. This is the javascript component that can 

Content in HiGlass is organized into tracks. Tracks can be located along the sides of the view or in the center. Each track can contain one or more series. Series can be backed by data (line charts, heatmaps), or they can be derived from the data (tile ids, axes).

#### Adding a new track

The most elementary task in HiGlass is adding a track. This can be done by clicking on the '+' sign of the view header and selecting a location where to add the new track. The list of available tracks is pulled from our server and filtered according to which datatypes can be displayed in this location. Generally, 1D data (e.g. from bigWig files) can be displayed on horizontal and vertical tracks while 2D data (heatmaps from cooler files) can be displayed in the center.

Each dataset can often be displayed in multiple ways. A 2D dataset can be displayed as a heatmap or as a rendering of the tiles which it is retrieved as. 1D datasets can [currently] be displayed as lines or as tile outlines. Gene annotations can be displayed as exon-intron plots or as tile ids. 

![feb-01-2017 10-38-15](https://cloud.githubusercontent.com/assets/2143629/22513740/1f7e88ca-e86b-11e6-8455-ee1a584a1604.gif)

#### Resizing a view:

Individual views can be resized but they always expand to fill the available vertical space.

![feb-01-2017 10-46-19](https://cloud.githubusercontent.com/assets/2143629/22513921/b22f8174-e86b-11e6-8f3f-8cd249f0311c.gif)

#### Adding and removing views:

New views can be created by copying existing views. They can then be edited to display different data.

![feb-01-2017 10-48-05](https://cloud.githubusercontent.com/assets/2143629/22514018/f5ca62f0-e86b-11e6-8278-b2516cbc0ecb.gif)

#### Replacing tracks

A common task is to replace an existing track with another. This can be accomplished by either first closing the original track and then adding a new one in its place or simply selecting `Replace track` from a track's configuration menu:

![feb-01-2017 10-51-30](https://cloud.githubusercontent.com/assets/2143629/22514162/6b63c92a-e86c-11e6-89fd-2ff31eb97ec2.gif)

#### Changing the heatmap's colormap

The colormap for contact matrices can be changed from the 'track config' menu at the upper right corner of the heatmap. From there one can select from a number of preset color maps (`afmhot`, `hot`, `jet` ...):

<img src="https://cloud.githubusercontent.com/assets/2143629/22408716/5fb7338c-e64b-11e6-9e6f-e4699c8c5288.png"
     width="500px" />

These presets roughly correspond to the some of the examples available from [`matplotlib`](http://matplotlib.org/examples/color/colormaps_reference.html) and are defined in the file `app/scripts/config.js`. 

Custom color map values can also be set by selecting 'Custom ...':

<img src="https://cloud.githubusercontent.com/assets/2143629/22408898/f737494c-e64e-11e6-8962-74306827541c.png"
    width="200px" />

There are also a number of preset colormaps that can be selected:

![feb-01-2017 10-52-23](https://cloud.githubusercontent.com/assets/2143629/22514199/8c6a0c38-e86c-11e6-80bf-1d1bf377ac66.gif)

#### Adding track labels

Track labels display the name of the dataset being displayed. Beware that having multiple series will lead to overlapping labels at the moment. This will be fixed in future releases.

![feb-01-2017 10-54-03](https://cloud.githubusercontent.com/assets/2143629/22514282/cd5a4078-e86c-11e6-86f3-2ee7adb43240.gif)



