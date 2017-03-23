<p align="center">
  <img src="https://cloud.githubusercontent.com/assets/2143629/22693253/7bd25774-ed10-11e6-8927-e8134c2e6f9e.png" />
</p>

Gene annotations show where genes are located on a given genome. When zoomed in, the full exon-intron structure is shown. Because genes can be transcribed into numerous isoforms, we calculate an overlapping union of the known exons for each gene and display that. More details can be found on the [Dipslaying gene annotations wiki page](Working-Caveats). 

### Available options

#### plusStrandColor and minusStrandColor

The colors for the annotations on each strand can be changed via the _+ Strand Color_ and _- Strand Color_ configuration options in the *Configure Series* menu.

<p align="center">
 <img src="https://cloud.githubusercontent.com/assets/2143629/24272087/1236c23c-0ff2-11e7-98ea-27f03247f139.png" />
</p>

Annotations are tiled and require a server and tilesetUid. The `labelPosition` option can either be omitted or set to `hidden` if no label is desired.

#### Example configuration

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
