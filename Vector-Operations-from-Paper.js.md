paperjs support some mathematical operations (+,- * /) among some primary geometric shapes : 
* Point
* Size
* Rectangle

another handy feature from paper.js is object conversion. `An important feature of Paper.js is its flexibility in parameter conversion when passing values to functions. In these situations, all basic types can alternatively be described as arrays or as plain JavaScript objects. `

    object.position = view.center + [100,100]

here object has a property name position, whose data type is Point; view is a global object, its center is also of Point type. we can use operation '+' to do addition directly,  and [100,100] will be converted into an Point object before addition.

please check [Paperjs Documentation](http://paperjs.org/tutorials/geometry/) for detail.

### Vector Geometry in [Paperjs](http://paperjs.org/tutorials/geometry/vector-geometry/) 
2D vector calculation is useful for drawing. mpaper introduces some constants as global env variables.
*  const ORIGIN = new Point([0,0]) 
*  const UP = new Point([0,1]) 
*  const DOWN = new Point([0,-1]) 
*  const RIGHT = new Point([1,0]) 
*  const LEFT = new Point([-1,0]) 
*  const X_AXIS = new Point([1,0]) 
*  const Y_AXIS = new Point([0,1]) 
*  const UL = new Point([-1,1]) 
*  const UR = new Point([1,1]) 
*  const DL = new Point([-1,-1]) 
*  const DR = new Point([1,-1]) 
