### Absoluate Layout

mpaper.js has exposed a global env variable view which is current active view. we can get view's center by:
    
    //center is a Point object
    center = view.center

 
> as center is a Point object, we can use '+' to do simple addition and subtract.

    object.position = center + [100,-100]

we move object to a place with its center at : ` x = center.x + 100; y = center.y -100;`

### Layout Using Group Object
We can arrange a list of object into grid-style layout using Group object.
* align: function(vertical, gap, exclude)
> * vertical : boolean type.
> * gap : gap between elements.
> * exclude : (optional) excluded object in the group for alignment.
* align_grid: function(numrows, numcols, gap, exclude)
> * numrows : number of rows in the grid
> * numcols : number of columns in the grid
> * gap : gap among cells
> * exclude : (optional) excluded object in the group for alignment.

### Layout Using Table
![table-1](https://user-images.githubusercontent.com/846322/169299563-9af197f9-3510-41aa-a6fe-201809c619a5.png)

    project.useBuiltinStyle('dark');
       center = view.center;  
          table =  new  Table( {  
          area: [100,100,300,200],
           data: [["First", "Second"],  ["Third","Fourth"]],
           row_labels:  [ "R1", "R2" ],
           col_labels:  [ "C1" ,  "C2" ],
           strokeColor: 'red',
           fillColor: 'blue',
           strokeWidth: 1
        }); 
      Create({target: table}) 
          table2 =  new  Table( {  
          area: [450,100,300,200],
          data: [["First", "Second"],  ["Third","Fourth"]],
          row_labels:  [ "R1", "R2" ],
          col_labels:  [ "C1" ,  "C2" ],
          strokeColor: 'red',
          fillColor: 'blue',
          strokeWidth: 1,
          include_outer_lines: true
        }); 
          table3 =  new  Table( {  
          area: [800,100,300,200],
          data: [["First", "Second"],  ["Third","Fourth"]],
          row_labels:  [ "R1", "R2" ],
          col_labels:  [ "C1" ,  "C2" ],
          strokeColor: 'red',
          fillColor: 'blue',
          strokeWidth: 1,
          include_outer_lines: true,
          background_rectangle_color: 'pink'
        });
        Create({target: [table2, table3]}) 
          table =  new  Table( {  
          area: [100,350,300,200],
           data: [["First", "Second"],  ["Third","Fourth"]],
           row_labels:  [ "R1", "R2" ],
           col_labels:  [ "C1" ,  "C2" ],
           strokeColor: 'red',
           fillColor: 'blue',
           strokeWidth: 1,
           row_config:[0.2,0.3,0.5],
           col_config:[0.2, 0.5,0.3]
        });
        Create({target: [table ]})
          table =  new  Table( {  
          area: [450,350,300,200],
           data: [["First", "Second"],  ["Third","Fourth"]],
           row_labels:  [ "R1", "R2" ],
           col_labels:  [ "C1" ,  "C2" ],
           strokeColor: 'red',
           fillColor: 'blue',
           strokeWidth: 1, 
           line_config: {
               strokeColor: 'green',
               strokeWidth: 5,
           },
           text_config: {
              strokeColor: 'yellow',
              fontSize: 12,
           },
        });
        Create({target: [table ]})
          table =  new  Table( {  
          area: [800,350,300,200],
           data: [["First", "Second"],  ["Third","Fourth"]],
           row_labels:  [ "R1", "R2" ],
           col_labels:  [ "C1" ,  "C2" ],
           strokeColor: 'red',
           fillColor: 'blue',
           strokeWidth: 1, 
           cell_bg_color: 'yellow',
           line_config: {
               strokeColor: 'green',
               strokeWidth: 5,
           },
           text_config: {
              strokeColor: 'purple',
              fontSize: 12,
           },
        });
        Create({target: [table ]})

