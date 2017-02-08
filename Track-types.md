## Heatmap

<img src="https://cloud.githubusercontent.com/assets/2143629/22694089/c81ed51e-ed13-11e6-959b-44748560a142.png" width="250px" align="right"/>

The heatmap is one of the central plot types in HiGlass. It depicts matrices by coloring each cell according to its value. Data is pulled in remotely from a server and rendered client-side. This configuration gives us the opportunity to dynamically change how the data is displayed by changing it's scaling and color mapping.

**Example configuration**

```json
  {
    "server": "/api/v1",
    "tilesetUid": "CQMd6V_cRw6iCI_-Unl3PQ",
    "type": "heatmap",
    "position": "center",
    "options": {
      "colorRange": [ "#FFFFFF", "#F8E71C", "#F5A623", "#D0021B"],
      "maxZoom": null
    }
  }
```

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

Horizontal lines tracks display 1D tiled data. They can be adorned with an axis using the `axisPositionLeft` option. The default value is `right`, but can be set to `null` or `hidden` if no axis is desired.

**Example configuration**

```
   {
    "server": "http://higlass.io/api/v1",
    "tilesetUid": "b6qFe7fOSnaX-YkP2kzN1w",
    "type": "horizontal-line",
    "options": {
        "axisPositionHorizontal": "left"
    }
  }
```