### updater
Every geometric figure has a method `addUpdater()`. we can register multiple updater to a single object.

    /**
     * addd updater
     * @name Item#addUpdater
     * @function
     * @param {Function} update_func
     * @param {Number} duration  optional default value = 0. 
     * if 0, means updater has no time duration. 
     * if > 0, callback will receive an additional value : progress. when duration is done, updater will stop and removed.  
     * @param {Number} index  optional    The index at which the new updater should be added in ``this.updaters``.
            In case ``index`` is ``undefined`` the updater will be added at the end.
   
     * @return {Item} wrapped updater   
     */
    addUpdater:function(update_func,  duration, index, doneCallback){ 

![updater-](https://user-images.githubusercontent.com/846322/168999779-229bad6c-7854-422e-af01-c24c7ef75cf2.gif)

    project.useBuiltinStyle('dark');  
         center = view.center;
         line1 = new Path.Line(center, center + [400,0]);   
        line1.strokeColor = 'orange';
        line1.fillColor = 'orange';  
         path = new Path.Star({
               center: [50, 50],
               points: 12,
               radius1: 10,
               radius2: 20,
               fillColor: 'white'
           });
        Create({target: [line1,path]})
 
         totalLen = line1.length; 
         aupdater = function(event, progress){  
               preLoc =  line1.getLocationAt(totalLen*progress);
              path.position = new Point(preLoc.point.x, preLoc.point.y); 
        };
        
        path.addUpdater( aupdater , 5);

### Moving Restriction
Moving restriction is an important feature for interactive animation. for example, when user drag a data point belonging to a function, it should move along a function curve.
mpaper.js uses updater to implement moving restriction function. there are some builtin moving restrictions.

    /* new MoveRestriction({
     *      host : ...
     *      pos_control : {   //define PositionControl type. if is undefined, use type='center'
     *               shape: ..,
     *               type: ...,
     *       } 
      *      type : ...   'mrs_x', 'mrs_y'.....
     * })
     */

valid values for type: 
> > * **'mrs_x'**:   move_restriction_on_x   (can only move on x direction)
> > * **'mrs_y**':   move_restriction_on_y  (can only move on y direction)
> > * **'mrs_range_x'**  move_restriction_on_x range (can only move on x range)
> > > * type: mrs_range_x,
> > > * min:  min x value
> > > * max:  max x value
> > *  **'mrs_range_y'**  move_restriction_on_y range (can only move on y range)
> > > * type: mrs_range_y,
> > > * min:  min y value
> > > * max:  max y value 
> >  * **'mrs_range'**  move_restriction_on_ rectangle range (can only move on area controlled by x -y range)
> > > * type: mrs_range,
> > > * min:  min x value
> > > * max:  max x value
> > > * min2:  min y value
> > > * max2:  max y value 
> >  * **'mrs_shape'**  move_restriction_on_ shape border or on path 
> > > * type: mrs_range,
> > > * shape: a path,
> > > * onborder: false|true ,  default is true 
> >  * **'mrs_move_with'**  move_with a shape, keep distance and direction
> > > * type: mrs_move_with,
> > > * shape: a path  
> > * **'move_tracking'**  not a move restriction, but callback to update self moving location
> > > * type: mrs_move_with,
> > > * shape: a path ,
> > > * callback:  function(x_diff, y_idd);

![move-restriction](https://user-images.githubusercontent.com/846322/169028918-8bbf9c7e-63ca-4419-a91b-f9490037f5f2.gif)