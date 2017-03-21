## Horizontal and vertical heatmaps

<img src="https://cloud.githubusercontent.com/assets/2143629/22811173/44647e28-ef0b-11e6-8411-89a5f65d7985.png" align="left" width="60px"/>

<img src="https://cloud.githubusercontent.com/assets/2143629/22811107/e0e51a6a-ef0a-11e6-8654-f805c0e82e14.png" height="60px" align="right"/>

The horizontal heatmap track is similar to the regular heatmap but it is rotated 45 degrees so that the diagonal lies along the x-axis. While it shows 2D data, this view is technically a 1D track and can be added to the top, left, right, or center track regions.

<img src="https://cloud.githubusercontent.com/assets/2143629/22811285/d62de24a-ef0b-11e6-99f2-137fe2fc58c3.png" width="400px" align="right" />

In the top and bottom configurations, the default is for the diagonal to be facing down. In the left and right configurations, the default is for the diagonal to face right. This default can be changed by selecting `yes` on the `Flip heatmap` option.

**Example config**

```json
  {
    "tilesetUid": "CQMd6V_cRw6iCI_-Unl3PQ",
    "server": "http://higlass.io/api/v1",
    "position": "center",
    "type": "horizontal-heatmap",
    "height": 120,
    "options": {
      "maxZoom": null,
      "labelPosition": "bottomRight",
      "colorRange": [
        "#FFFFFF","#F8E71C","#F5A623","#D0021B"
      ],
    }
  }
```

### Options

Horizontal and vertical heatmaps have the same options as regular heatmaps. See the `Heatmap` section above for more information.

## Chromosome grid

<img src="https://cloud.githubusercontent.com/assets/2143629/22594393/e7a73226-e9f0-11e6-898e-f2bb67accdb7.png" width="300px" align="right"/>

The chromosome grid can be overlayed on top of heatmaps to show where the 1-based chromosome boundaries are. 

**Example configuration**

```
  {
      'type': '2d-chromosome-grid',
      'position': 'center',
      'chromInfoPath': "//s3.amazonaws.com/pkerp/data/hg19/chromSizes.tsv",
  }
```

The property `chromInfoPath` should be a link to a file which contains the chromosome sizes:

```
chr1	249250621
chr2	243199373
chr3	198022430
...
```


## Chromosome axis

![image](https://cloud.githubusercontent.com/assets/2143629/22693935/45397280-ed13-11e6-84b9-aaf784602258.png)

The chromosome axis shows the current position within a given chromosome. When zoomed out far enough, the numbers disappear showing only the chromosome names.

![image](https://cloud.githubusercontent.com/assets/2143629/22693761/9bb4aafe-ed12-11e6-85f4-103864003f3c.png)

Because different genome builds have different chromosomes, the chromosome axis requires a list of chromosome sizes to function properly.

**Example configuration**

```json
  {
    "chromInfoPath": "//s3.amazonaws.com/pkerp/data/hg19/chromSizes.tsv",
    "type": "vertical-chromosome-labels",
    "position": "top",
    "name": "Chromosome Labels (hg19)"
  }
```

## Regular axis

![image](https://cloud.githubusercontent.com/assets/2143629/22694333/d3da8a96-ed14-11e6-8e8c-1aae4a13c90a.png)

The regular axis track shows absolute positions along a given axis. It does not distinguish between chromosomes and is thus included primarily for debugging purposes.

**Example configuration**

```json 
{
    "type": "top-axis",
    "position": "top",
    "name": "Top Axis"
}
```

## Gene annotations

![image](https://cloud.githubusercontent.com/assets/2143629/22693253/7bd25774-ed10-11e6-8927-e8134c2e6f9e.png)

Gene annotations show where genes are located on a given genome. When zoomed in, the full exon-intron structure is shown. Because genes can be transcribed into numerous isoforms, we calculate an overlapping union of the known exons for each gene and display that. More details can be found on the [working caveats page](https://github.com/hms-dbmi/higlass/wiki/Working-Caveats). 

Annotations are tiled and require a server and tilesetUid. The `labelPosition` option can either be omitted or set to `hidden` if no label is desired.

**Example configuration**

```json
  {
    "type": "vertical-gene-annotations",
    "width": 60,
    "tilesetUid": "OHJakQICQD6gTD7skx4EWA",
    "server": "/api/v1",
    "position": "left",
    "name": "Gene Annotations",
    "options": {
        "labelPosition": "bottomRight"
    }
  }
``` 

## Line Tracks

![image](https://cloud.githubusercontent.com/assets/2143629/22760024/ba89ebfe-ee22-11e6-881c-a2a9c2efadfe.png)

Horizontal lines tracks display 1D tiled data as a line. 

### Configurable options

#### Label position

<img src="https://cloud.githubusercontent.com/assets/2143629/23868472/ef542d30-07f5-11e7-80f5-b4047b09a85e.png" align="left"/>

The label position indicates where the name of the track will be drawn. The example on the left has been labelled as "wgEncodeSydhTfbsGm12878Rad21IggrabSig.hitile". The available values are `topLeft`, `topRight`, `bottomLeft`, `bottomRight`, and `hidden`.

#### Axis position

They can be adorned with an axis using the `axisPositionHorizontal` option. The default value is `right`, but can be set to `null` or `hidden` if no axis is desired. For vertical line axes use the `axisPositionVertical` option with available options `top`, `bottom` and `hidden`.

#### Stroke color

<img src="https://cloud.githubusercontent.com/assets/2143629/23868135/b4ad465e-07f4-11e7-88b9-b8b018e09d87.png" width="100px" align="left"/>

The stroke color determines how to color the drawn line. It can be configured using hex or word colors in the config file or selected from the presets shown in the track config menu.

**Example configuration (horizontal line)**

```
   {
    "server": "http://higlass.io/api/v1",
    "tilesetUid": "b6qFe7fOSnaX-YkP2kzN1w",
    "type": "horizontal-line",
    "options": {
            labelPosition: 'topLeft',
        "axisPositionHorizontal": "left",
           lineStrokeColor: 'blue',
    }
  }
```

**Example configuration (vertical line)**


```
   {
    "server": "http://higlass.io/api/v1",
    "tilesetUid": "b6qFe7fOSnaX-YkP2kzN1w",
    "type": "vertical-line",
    "options": {
        "axisPositionVertical": "right"
    }
  }
```

## Viewport Projection

<img src="https://cloud.githubusercontent.com/assets/2143629/23772712/01fa0658-04ea-11e7-9000-5c9739253ed9.png" width="400px" align="left"/>

<img src="https://cloud.githubusercontent.com/assets/2143629/23772980/208c2960-04eb-11e7-9946-b17ee538f766.png" width="250px" align="right"/>


The viewport projection track shows the bounds of one view on another. It is useful when showing the same dataset at two different resolutions. To instantiate it, select the settings of the target view (the one whose bounds we want to draw) and click 'Show this viewport on'. This will then let you select another track (2D) onto which to display the bounds of the target view. 

### Available options

* `projectionFillColor`: The color with which to fill the viewport projection box. Can be specified as a name (e.g. "red"), a hex value (e.g. #f00) or an rgb string(e.g. rgb(255,0,0))
* `projectionStrokeColor`: The color of the stroke for the projection box.
* `projectionFillOpacity`: The opacity of the fill of the projection (0 to 1).
* `projectionStrokeOpacity`: The opacity of the stroke of the projection (0 to 1).

**Example configuration**

```json
  {
    "uid": "FI58zIkYQKe2S--8x6Iwfg",
    "type": "viewport-projection-center",
    "fromViewUid": "A4tM32baS9qnYB0HCAiuTg",
    "options": {},
    "name": "Viewport Projection",
    "options": {
        "projectionFillColor": "#777",
        "projectionStrokeColor": "#777",
        "projectionFillOpacity": 0.3,
        "projectionStrokeOpacity": 0.3
    }
  }
```


