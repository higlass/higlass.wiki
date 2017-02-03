#### Chromosome grid (`center`)

<img src="https://cloud.githubusercontent.com/assets/2143629/22594393/e7a73226-e9f0-11e6-898e-f2bb67accdb7.png" width="300px" align="right"/>

The chromosome grid can be overlayed on top of heatmaps to show where the 1-based chromosome boundaries are. 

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

