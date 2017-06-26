## Views

Views are visible units with their own x and y scales. Every track within a unit shares the same view-wide x and y scales. 2D tracks in the middle use both the view-wide x and y scales. Horizontal tracks use the view-wide x scale and ignore the y. They can define their own y scale (as in Line tracks) that scales values in the track or they can simply display information without a y scale (gene annotations). Vertical tracks ignore the view-wide x scale and can define their own.

All tracks share the same scaling factor.

## Adding new views

New views are created by clicking the **copy view** icon on the right side of the view header. The newly created view will be a copy of the view on which the icon was clicked. When created, it will try to place itself at nearest available position moving left to right, top to bottom.

<img src="https://cloud.githubusercontent.com/assets/2143629/22770478/d796dd92-ee5e-11e6-994f-2ef2bbbea722.png" width="600px" />

## Closing views

Views are closed by clicking the **close view** icon. The vertical space which is occupied by a view can then be compacted by views below it.

## Cross-view operations

Cross view operations involve transferring or linking parameters (such as scaling factor and location) between two separate views. They are always initiated from the **view settings** menu and always involve the selection of a **target** view. When a cross-view operation such as taking the zoom level is initiated, a target view selector appears as green overlay. Hovering over different views moves the target view selector to that view. Clicking on a target performs the operation between the source view (the one which initiated the operation) and the target view (which was selected).

<img src="https://cloud.githubusercontent.com/assets/2143629/22771068/942f25d8-ee62-11e6-9cf4-6f252a2b2c6b.png" 
width="600px"/>

## View synchronization

While scales between views are generally independent, it is possible to take to transfer the scales of one view onto another. 

### Take zoom from

Taking the zoom from a different view sets the scaling factor of this view to that of the target view. Both views remain centered on the same point that they were centered on before the operation.

<img src="https://cloud.githubusercontent.com/assets/2143629/22770669/1911bde0-ee60-11e6-8aba-a333718ffd35.png"
width="300px" align="right" />


### Take location from

Taking the location from a different view sets the center of this view (along both the view-wide x and y axes) to the the center of the target view.

### Take location and zoom from

Taking the location and zoom from a different view centers and zooms this view on the same location (e.g. same center point) as the target view.


## View linking

<img src="https://cloud.githubusercontent.com/assets/2143629/22770750/ccc72e4c-ee60-11e6-9e75-d519b102cf79.png"
width="250px" align="right" />

Having independent view-wide x and y scales is useful for displaying different regions in different views, but there are situations when we may want to link (lock) scales between views. This operation maintains a constant difference between either the center points or scale factors of two views. This constant difference is equal to the difference in the parameter (center point or scale factor) at the time of linking.

It is entirely possible to link more than two views. The pairwise differences in parameters are maintained between all of the members of the **zoom group**.

### Linking views by zoom level (scale factor)

Views linked by zoom level maintain a constant zoom separation. When one view is zoomed, the other linked views follow. The locations remain free and panning is unconstrained between views.

### Linking views by location (center point)

Views linked by location maintain a constant separation of their center points. They may be scaled independent of each other but the difference in center point location remains constant. Note that zooming often modifies the center point so zooming operations may appear to move both views but this is simply a byproduct of the ability to zoom into points away from the center.

### Linking views by zoom and location

Views linked by zoom level and location always maintain a constant separation between both parameters. Zooming in one zooms or moves in the other.

### Unlinking

Any parameter linking can be removed from the **view settings** menu.

<img src="https://cloud.githubusercontent.com/assets/2143629/22770947/f874e36c-ee61-11e6-9e3c-21ba02487f90.png"
width="250px" align="right" />

### Syncing and linking at same time

A common operation is taking the zoom level and location from a different view and linking their zooms and locations. This is useful when one wishes to compare identical locations in multiple samples. While this operation can be accomplished by first **taking the zoom and location** and then **linking the zoom and location**, we've also included a convenience menu option which performs both operations with one action.

### Searching for a gene or genomic coordinate

It's possible to search for a particular locus using the genome position search box:

![image](https://user-images.githubusercontent.com/2143629/27561033-83c7e844-5a94-11e7-8720-e9af85499026.png)

If the genome position search box isn't visible, it can be enabled by toggling it in the view config menu:

<img src="https://user-images.githubusercontent.com/2143629/27560996-5410137e-5a94-11e7-8861-b8a28280542a.png"
 />
