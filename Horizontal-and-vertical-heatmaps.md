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
