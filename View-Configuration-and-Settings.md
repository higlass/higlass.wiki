## Views

Views are visible units with their own x and y scales. Every track within a unit shares the same view-wide x and y scales. 2D tracks in the middle use both the view-wide x and y scales. Horizontal tracks use the view-wide x scale and ignore the y. They can define their own y scale (as in Line tracks) that scales values in the track or they can simply display information without a y scale (gene annotations). Vertical tracks ignore the view-wide x scale and can define their own.

All tracks share the same scaling factor.

## Adding new views

New views are created by clicking the **copy view** icon on the right side of the view header. The newly created view will be a copy of the view on which the icon was clicked. When created, it will try to place itself at nearest available position moving left to right, top to bottom.

<img src="https://cloud.githubusercontent.com/assets/2143629/22770478/d796dd92-ee5e-11e6-994f-2ef2bbbea722.png" width="600px" />

## Closing views

Views are closed by clicking the **close view** icon. The vertical space which is occupied by a view can then be compacted by views below it.

## View scale taking (transfer)

## View scale linking

Having independent view-wide x and y scales is useful for displaying different regions in different views, but there are situations when we may want to link scales between views.

## Linking views by zoom level