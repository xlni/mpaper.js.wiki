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
