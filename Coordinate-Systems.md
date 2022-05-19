### Number Lines
> * x_range
> > *  The ``[x_min, x_max, x_val_step]`` values to create the line. 
> * include_ticks
> > *  Whether to include ticks on the number line. 
> * numbers_with_elongated_ticks
> > *  An iterable of specific values with elongated ticks. 
> * include_tip
> > *  Whether to add a tip to the end of the line. 
> * nclude_numbers
> >Whether to add numbers to the tick marks. The number of decimal places is determined by the step size, this default can be overridden by ``decimal_number_config``.
> * value_scaling
> > *  The way the ``x_range`` is value is scaled, i.e. :class:`~.LogBase` for a logarithmic numberline. Defaults to :class:`~.LinearBase`.
> * font_size
> > *  The size of the label mobjects. Defaults to 18.
> * label_direction
> > *  The specific position to which label mobjects are added on the line.
> * label_constructor
> > *  Determines the mobject class that will be used to construct the labels of the number line. 
> * decimal_number_config
> > *  Arguments that can be passed to :class:`~.numbers.DecimalNumber` to influence number mobjects.
> * numbers_to_exclude
> > *  An explicit iterable of numbers to not be added to the number line.
> * numbers_to_include
> > *  An explicit iterable of numbers to add to the number line
> * numbers_to_include_color
> > *  used to mark numbers_to_include
> * dynamic_step_value
> > *  change step value on length changes  [0,10,2],  step value is 2
> * fixed_step_length
> > *  keep step length unchanged on length change.   [0,10,2]  2 is step value, step-length is rendered length for step value when length changes, fixed_step_length means  changes of value ranges for whole axis.
 
![numberline-3](https://user-images.githubusercontent.com/846322/169056178-0c111d3a-dbf8-41ef-a073-43daea5b9224.gif)

    project.useBuiltinStyle('dark');  
       center = view.center; 
        l1 =  new  NumberLine( {  
            from: [100,100],
            to: [400,100],
            x_range:[-10, 10, 2], 
            numberColor: 'strokeColor',
            strokeColor: 'red',
            include_label:true, 
            strokeWidth: 3,
        });
        l1.strokeColor = 'red';
        l1.strokeWidth = 3; 
        Create({target: l1});

        //test  tick_length
        l2 =  new  NumberLine( {  
          from: [100,150],
          to: [400,150],
          x_range:[-10, 10, 2], 
          numberColor: 'strokeColor',
          strokeColor: 'red',
          include_label:true, 
          strokeWidth: 3,
          tick_length : 15,
      });
      l2.strokeColor = 'red';
      l2.strokeWidth = 3; 
      Create({target: l2});

        //exclude_origin_tick and numbers_to_exclude
        l3 =  new  NumberLine( {  
          from: [100,200],
          to: [400,200],
          x_range:[-10, 10, 2], 
          numberColor: 'strokeColor',
          strokeColor: 'red',
          include_label:true, 
          strokeWidth: 3,
          tick_length : 15,
          exclude_origin_tick : true,
          numbers_to_exclude: [-4,8]
      });
      l3.strokeColor = 'red';
      l3.strokeWidth = 3; 
      Create({target: l3});

      //test numbers_to_include
      l4 =  new  NumberLine( {  
        from: [100,250],
        to: [400,250],
        x_range:[-10, 10, 2], 
        numberColor: 'strokeColor',
        strokeColor: 'red',
        include_label:true, 
        strokeWidth: 3,
        tick_length : 15, 
        numbers_to_include:[3.3],
        numbers_to_include_color: 'green'
    });
    l4.strokeColor = 'red';
    l4.strokeWidth = 3; 
    Create({target: l4});

      //test dynamic_step_value
      l5 =  new  NumberLine( {  
        from: [100,300],
        to: [400,300],
        x_range:[-10, 10, 2], 
        numberColor: 'strokeColor',
        strokeColor: 'red',
        include_label:true, 
        strokeWidth: 3,
        tick_length : 15,  
        dynamic_step_value: true,
    });
    l5.strokeColor = 'red';
    l5.strokeWidth = 3;
    l5.setVertexDraggable(true) 
    Create({target: l1});

    //test fontSize
    l6 =  new  NumberLine( {  
      from: [100,350],
      to: [400,350],
      x_range:[-10, 10, 2], 
      numberColor: 'strokeColor',
      strokeColor: 'red',
      include_label:true, 
      strokeWidth: 3,
      tick_length : 15,  
      dynamic_step_value: true,
      font_size: 25,
    });
    l6.strokeColor = 'red';
    l6.strokeWidth = 3; 
    l6.setVertexDraggable(true) 
    Create({target: l1});

#### Add control points to number line.
![numberline-4](https://user-images.githubusercontent.com/846322/169061769-54c8458b-9404-447f-a5e0-4f82843e042b.gif)

    l21 =  new  NumberLine( {  
          from: [100,700],
          to: [400,700],
          x_range:[-10, 10, 2], 
          numberColor: 'strokeColor',
          strokeColor: 'red',
          include_label:true, 
          strokeWidth: 3, 
        });
        l21.strokeColor = 'red';
        l21.strokeWidth = 3; 
        Create({target: l21});

       dot  =  new Path.Star({
          center: [200, 700],
          points: 12,
          radius1:  5,
          radius2: 10,
          fillColor: 'strokeColor'
        });
        dot.draggable = true;
        dot.addUpdater(new MoveRestriction({
              host :  dot,
              type :  'mrs_x'  
          }))
        dot.addUpdater(new MoveRestriction({
            host :  dot,
            type :  'move_tracking'  ,
            callback : function(x_diff, y_diff){
              l21.shift_by(x_diff)
            }
        }))
        Create({target: dot});
      
        //test  draggable change
       l22 =  new  NumberLine( {  
          from: [100,750],
          to: [400,750],
          x_range:[-10, 10, 2], 
          numberColor: 'strokeColor',
          strokeColor: 'red',
          include_label:true, 
          strokeWidth: 3, 
        });
        l22.strokeColor = 'red';
        l22.strokeWidth = 3; 
        Create({target: l22});
     
       dot2  =  new Path.Star({
          center: [200, 750],
          points: 12,
          radius1:  5,
          radius2: 10,
          fillColor: 'strokeColor'
        });
         dot2.draggable = true;
        dot2.addUpdater(new MoveRestriction({
              host :  dot2,
              type :  'mrs_x'  
          }))
        dot2.addUpdater(new MoveRestriction({
            host :  dot2,
            type :  'move_tracking'  ,
            callback : function(x_diff, y_diff){
                if(x_diff == 0) return; 
                   p = l22.p2v * (x_diff > 0 ? 1.05 : 0.95)  ;
                l22.adjust_ticks_by_scale_and_pos(p,0)
            }
        }))
        Create({target: dot2});


### Coordinate System
![coordsystem-2](https://user-images.githubusercontent.com/846322/169264088-78c436ff-ce39-4d9f-98c4-fc40cdc8910d.png)

    project.useBuiltinStyle('light');  
       center = view.center;  
       l1 =  new  CoordinateSystem.ByRenderAreaAndAxies( {  
                 render: [100, 100, 200, 200],
                 x_range:[-20, 10, 4], 
                 y_range:[-10,20,5], 
                 include_tip:true,
                 include_label:true,  
                 exclude_origin_tick: true, 
                strokeWidth: 3,
                strokeColor: 'color3'
        });    
      l2 =  new  CoordinateSystem.ByRenderAreaAndAxies( {  
               render: [350, 100, 200, 200],
               x_range:[-20, 12, 4], 
               y_range:[-10,20,5], 
               include_tip:true,
               include_label:true, 
               show_grid: true,
               grid_color: 'rgba(123,123,123,0.5)'  ,
               exclude_origin_tick: true,
          strokeWidth: 3,
          strokeColor: 'color2'
      }); 
      Create({target: [ l1,l2]});

### Function Curves
![coordsystem-3](https://user-images.githubusercontent.com/846322/169264152-a50b5ce5-eea6-400d-863f-ca3cd9b06606.png)

    project.useBuiltinStyle('dark');   
        project.configuration.frame_width = 1000;
        project.configuration.frame_height = 1000;
       center = view.center;  
       space =  new  CoordinateSystem.ByAxiesFullScreen( project, {   
                 x_range:[-10, 10, 4], 
                 y_range:[-10,20,5], 
                 include_tip:true,
                 include_label:true, 
                 show_grid: true,
                    strokeWidth: 3,
                    strokeColor: 'strokeColor',
                    dot_color: 'green',
                    draggable_origin: true,
                    draggable_x_dot: 1 ,
                    draggable_y_dot: 2 ,
        });
        path = new R9Function.Linear({
                  coord_system:  space,
                  func  : function(x){  return  2*x  +2; },
                  t_range:[-10,10,2],  
                  strokeWidth: 3,
                  strokeColor: 'color1'
             });
        path2 = new R9Function.ParameterFunc({
                  coord_system:  space,
                  func : function(t){  return [ Math.sin(2 * t), Math.sin(3 * t)]; },
                  t_range:[0, Math.PI],  
                  strokeWidth: 2,
                  strokeColor: 'color2',
                  scale_func: new LinearBase(3)
             });
        path3 = new R9Function.Circle({
            coord_system:  space,
            center: [1,1],
            radius: 2,
            strokeWidth: 2,
            strokeColor: 'color3',
            scale_func: new LinearBase(2)
        });   
        path4 = new R9Function.SVG({
            coord_system:  space,
            path_data :'M20,50c0,-16.56854 13.43146,-30 30,-30c16.56854,0 30,13.43146 30,30c0,16.56854 -13.43146,30 -30,30c-16.56854,0 -30,-13.43146 -30,-30z M50,60c5.52285,0 10,-4.47715 10,-10c0,-5.52285 -4.47715,-10 -10,-10c-5.52285,0 -10,4.47715 -10,10c0,5.52285 4.47715,10 10,10z',
            t_range:[-10,10],  
            strokeWidth: 2,
            strokeColor: 'red',
            scale_func: new LinearBase(0.1)
        });    
        path5  = new R9Function.SVG({
            coord_system:  space,
            path_data :'M20,50c0,-16.56854 13.43146,-30 30,-30c16.56854,0 30,13.43146 30,30c0,16.56854 -13.43146,30 -30,30c-16.56854,0 -30,-13.43146 -30,-30z M50,60c5.52285,0 10,-4.47715 10,-10c0,-5.52285 -4.47715,-10 -10,-10c-5.52285,0 -10,4.47715 -10,10c0,5.52285 4.47715,10 10,10z',
            t_range:[-10,10],  
            strokeWidth: 2,
            strokeColor: 'blue',
            keep_svg_unmapped: true 
        });    
        Create({target: [space, path, path2, path3, path4,path5]});

### Area Under Curve
 ![coordinate-system-4](https://user-images.githubusercontent.com/846322/169262920-c26af2e2-43d7-4db0-a94d-d3f94fece41e.gif)

    project.useBuiltinStyle('dark');   
        project.configuration.frame_width = 1000;
        project.configuration.frame_height = 1000; 
       Main();  
            space =  new  CoordinateSystem.ByAxiesFullScreen( project, {   
                   x_range:[-10, 10, 4], 
                   y_range:[-10,20,5], 
                   include_tip:true,
                   include_label:true, 
                   show_grid: true,
                      strokeWidth: 3,
                      strokeColor: 'color1', 
                      dot_color: 'red',
                      draggable_origin: true,
                      draggable_x_dot: 1 ,
                      draggable_y_dot: 2 ,
          }); 
          path = new R9Function.Linear({
              coord_system:  space,
              func  : function(x){  return  2*x  +2; },
              t_range:[-10,10,2],  
              strokeWidth: 3,
              strokeColor: 'red',
              fillColor: 'red'
         }); 
         Create({target: [space, path]}); 
         Wait(2); 
          areaUnderCurve = new  AreaUnderCurve({
              space : space,
              curve : path,
              start_x : -3,
              end_x : 5,
              num_rects: 10,
              fillColor: 'rgba(124,0,124,0.4)',
          }); 
          areaUnderCurve.setPostionControl();
          Create({target: areaUnderCurve}); 
         xx2_curve =   R9Function.ParameterFunc({
              coord_system:  space,
              func  : function(x){  return  0.2*x*x +2; },
              t_range:[-10,10,2],  
              is_param_func: false,
              strokeWidth: 3,
              strokeColor: 'color3', 
              
         }); 
         Create({target: [xx2_curve]}); 
         areaUnderCurve2 = new  AreaUnderCurve({
              space : space,
              curve : xx2_curve,
              start_x : -4,
              end_x : 4,
              num_rects: 20,
              fillColor: 'rgba(0,124,124,0.4)',
          });
          areaUnderCurve2.setPostionControl(); 
          Create({target: [areaUnderCurve2]});

