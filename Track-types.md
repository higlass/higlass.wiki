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
