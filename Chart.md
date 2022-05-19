### Simple Bar Chart
![barchart-1](https://user-images.githubusercontent.com/846322/169346679-942c2d9e-8080-42bb-96c4-f324c4b252bc.png)

    project.useBuiltinStyle('dark');  
       center = view.center;  
       l1 =  new  CoordinateSystem.createBarChart( {  
                 render: [100, 100, 300, 300], 
                 y_range:[-10,20,5],  
                strokeWidth: 3,
                strokeColor: 'red',
                values :[-4,5,7,13,18],
                bar_names : ['a','b', 'c', 'd', 'sdfs'], 
                bar_name_size : 24, 
                bar_colors :['green'], 
                bar_width : 12, 
                bar_fill_opacity : 0.5
        }); 
      Create({target: l1, duration:3})

### Bar Chart With Serveral Group of Data
![barchart-2](https://user-images.githubusercontent.com/846322/169347235-cc9d21de-beb4-4a62-a4f8-7c57ff716f7c.png)

    chart =  new  CoordinateSystem.createBarChart( {  
                 render: [100, 100, 300, 300], 
                 y_range:[-10,20,5],  
                strokeWidth: 3,
                strokeColor: 'red',
                values :[[-4,5,7 ],[ 4,15,7 ],[-4,-5,4 ],[14,15,17 ],[-4,15,-7 ]],
                bar_names : ['a','b', 'c', 'd', 'sdfs'], 
                bar_name_size : 12, 
                bar_colors :['Green'],  
                bar_fill_opacity : 0.8,
                duration:5
        }); 
       Create({target: chart, duration:3}) 

### Bar Chart With Animated Data Changes
![barchart-2](https://user-images.githubusercontent.com/846322/169348099-3f3a8777-5383-47e6-ac8f-5235fc3bfd67.gif)

    bar =  new  CoordinateSystem.createBarChart( {  
                 render: [100, 100, 300, 300], 
                 y_range:[-10,20,5],  
                strokeWidth: 3,
                strokeColor: 'red',
                values :[[-4,5,7 ],[ 4,15,7 ],[-4,-5,4 ],[14,15,17 ],[-4,15,-7 ]],
                bar_names : ['a','b', 'c', 'd', 'sdfs'], 
                bar_name_size : 12, 
                bar_colors :['red'],  
                bar_fill_opacity : 0.5  
        });
        Create({target: bar, duration:2})   
        Wait(1);
        v =  [[-6,8,2 ],[ 4,15,7 ],[ 4, 5,9 ],[ 4, 5, 7 ],[ 4, 5,17 ]];
        PlayCode( ' bar.changeValue( v, 3  ) ' );


