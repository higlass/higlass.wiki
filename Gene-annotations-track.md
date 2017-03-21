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
