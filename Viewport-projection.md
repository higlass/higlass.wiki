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


