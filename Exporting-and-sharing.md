
<img src="https://cloud.githubusercontent.com/assets/2143629/24457770/1d45497e-1465-11e7-89e9-990dddbdf10b.png" align="right" />

View compositions can be shared through the JSON configuration files defining them. Configuration files can be exported through the view config menu by either exporting as a JSON file or a hyperlink. To restore the composition, links can be clicked* and JSON files can be dragged onto the HiGlass client to load their contents.

<img src="https://cloud.githubusercontent.com/assets/2143629/24458221/49bdfc2a-1466-11e7-906a-75c6d2fbbe40.png" width="300px" />

Below is an example JSON config file. It contains separate sections for each view along with a host of other information defining how the views in HiGlass are laid out, how they're linked to each other. Within each view are section for the tracks that it contains. Track definitions point to the dataset which they render and contain additional styling information.

```json
{
  "editable": true,
  "zoomFixed": false,
  "trackSourceServers": [
      "higlass.io/api/v1"
  ],
  "exportViewUrl": "higlass.io/api/v1/viewconfs/",
  "views": [
    {
      "uid": "aa",
      "initialXDomain": [
            0,
            3000000000
      ],
      "autocompleteSource": "higlass.io/api/v1/suggest/?d=OHJakQICQD6gTD7skx4EWA&",
      "genomePositionSearchBoxVisible": true,
      "chromInfoPath": "//s3.amazonaws.com/pkerp/data/hg19/chromSizes.tsv",
      "tracks": {
        "top": [
          {
            "type": "horizontal-gene-annotations",
            "height": 60,
            "tilesetUid": "OHJakQICQD6gTD7skx4EWA",
            "server": "higlass.io/api/v1",
            "position": "top",
            "uid": "OHJakQICQD6gTD7skx4EWA",
            "name": "Gene Annotations",
          }
            ,
          {
            "chromInfoPath": "//s3.amazonaws.com/pkerp/data/hg19/chromSizes.tsv",
            "type": "horizontal-chromosome-labels",
            "position": "top",
            "name": "Chromosome Labels (hg19)"
          }
        ],
        "left": [
          {
            "type": "vertical-gene-annotations",
            "width": 60,
            "tilesetUid": "OHJakQICQD6gTD7skx4EWA",
            "server": "higlass.io/api/v1",
            "position": "left",
            "name": "Gene Annotations",
            "options": {
                "labelPosition": "bottomRight"
            }
          }
            ,
          {
            "chromInfoPath": "//s3.amazonaws.com/pkerp/data/hg19/chromSizes.tsv",
            "type": "vertical-chromosome-labels",
            "position": "top",
            "name": "Chromosome Labels (hg19)"
          }
        ],
        "center": [
          {
            "uid": "c1",
            "type": "combined",
            "height": 200,
            "contents": [
              {
                "server": "higlass.io/api/v1",
                "tilesetUid": "CQMd6V_cRw6iCI_-Unl3PQ",
                "type": "heatmap",
                "position": "center",
                "options": {
                  "colorRange": [
                    "#FFFFFF",
                    "#F8E71C",
                    "#F5A623",
                    "#D0021B"
                  ],
                  "maxZoom": null
                }
              }
              ,
              {
                  "type": "2d-chromosome-grid",
                  "position": "center",
                  "chromInfoPath": "//s3.amazonaws.com/pkerp/data/hg19/chromSizes.tsv",
              }

            ],
            "position": "center"
          }
        ],
        "right": [],
        "bottom": []
      }
    }
  ],
  "zoomLocks": {
    "locksByViewUid": {},
    "zoomLocksDict": {}
  }
};
```

