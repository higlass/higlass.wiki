![image](https://cloud.githubusercontent.com/assets/2143629/22760024/ba89ebfe-ee22-11e6-881c-a2a9c2efadfe.png)

Horizontal lines tracks display 1D tiled data as a line. 

### Value scaling

The values in a line are scaled according to the minimum and maximum visible values in the currently visible tiles (the so-called "visible values"). If the default linear scaling is selected, then values are scaled linearly from the minimum to the maximum visible values. If log scaling is selected, then to avoid having to scale values equal to 0, a pseudocount equal to the median of the "visible" values is added to each value and values are scaled from `log(median_value) to log(max_value+median_value)`.

### Configurable options

#### Label position

<img src="https://cloud.githubusercontent.com/assets/2143629/23868472/ef542d30-07f5-11e7-80f5-b4047b09a85e.png" align="left"/>

The label position indicates where the name of the track will be drawn. The example on the left has been labelled as "wgEncodeSydhTfbsGm12878Rad21IggrabSig.hitile". The available values are `topLeft`, `topRight`, `bottomLeft`, `bottomRight`, and `hidden`.

#### Axis position

<img src="https://cloud.githubusercontent.com/assets/2143629/24264923/3ae6aef0-0fd8-11e7-8aa5-495cf5ea7836.png" width="70px" align="left"/>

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
