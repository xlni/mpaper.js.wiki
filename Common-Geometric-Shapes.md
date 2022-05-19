### Common Shapes
> * Line  [Paper.js Docs](http://paperjs.org/reference/path/#path-line-from-to)
> * PolyLine  [Paper.js Docs]()
> * Circle [Paper.js Docs](http://paperjs.org/reference/path/#path-circle-center-radius)
> * Annulus

![annuns](https://user-images.githubusercontent.com/846322/169292700-cab44d38-ff3b-49aa-b156-e61829e8ec1d.png)

    project.useBuiltinStyle('dark'); 
        path3 =   new Path.Annulus({
             center: [200, 200],
             inner_radius: 30,
             outer_radius : 50,
             strokeColor: 'orange',
             fillColor: 'red', 
             strokeWidth: 0,
        });  
           path4 =   new Path.Annulus({
            center: [400, 200],
            inner_radius: 30,
            outer_radius : 50,
           strokeColor: 'orange',
             fillColor: 'red',
            inner_color: 'blue',
            strokeWidth:0
       }); 
       Create({targets: [path3, path4 ], delay: 3});
> * Rectangle [Paper.js Docs](http://paperjs.org/reference/path/#path-rectangle-rectangle)
> * Ellipse [Paper.js Docs](http://paperjs.org/reference/path/#path-ellipse-object)
> * Arc [Paper.js Docs](http://paperjs.org/reference/path/#path-arc-from-through-to)
> * RegularPolygon [Paper.js Docs](http://paperjs.org/reference/path/#path-regularpolygon-object)
> * Star [Paper.js Docs](http://paperjs.org/reference/path/#path-star-center-points-radius1-radius2)  

### LabeledDot
![AnnotedDot](https://user-images.githubusercontent.com/846322/169267895-52f3bd16-31c2-406a-bcb3-b64ef407acaf.png)

    project.useBuiltinStyle('dark');   
        text1 = new LabeledDot({ 
            fillColor: 'bgColor1',
            strokeColor: 'color1', 
            fontSize: 20,
            content: 'A'
        }); 
        text2 = new LabeledDot({ 
            fillColor: 'bgColor2',
            strokeColor: 'color2', 
            fontSize: 20,
            content: 'de fg hi jk lnm', 
            r9textstyle :  [{"ry": 1, "rh": 30, "start": 0, "end": 2 },{"b": 1, "stroke": "rgba(255, 59,0, 1.0)", "ry": 1, "rh": 30, "start": 3, "end": 4 },{"ry": 1, "rh": 30, "start": 5, "end": 8 },{"stroke": "rgba(0, 76,227, 1.0)", "ry": 1, "rh": 30, "start": 9, "end": 10 },{"ry": 1, "rh": 30, "start": 11, "end": 14 }]
          });
        text3 = new LabeledDot({   
            fontSize: 20,
            fillColor: 'bgColor1',
            strokeColor: 'color2', 
            corner:5,
            borderWidth:1,
            textXOffset:10,
            textYOffset:3,
            content: 'text'
        });
        text4 = new LabeledDot({ 
            fillColor: 'fillColor',
            strokeColor: 'strokeColor', 
            fontSize: 20,
            bgColor:'green',
            borderColor:'pink',
            corner:5, 
            textXOffset:10,
            textYOffset:3,
            content: '2'
        });
        text5 = new LabeledDot({ 
            fillColor: 'red',
            strokeColor: 'blue', 
            bgColor:'green',
            fontSize: 20,
            content: 'sA2'
        });
        group = new Group(text1, text2, text3, text4, text5);
        group.align(false, 20);
        Create({target: group});

***
#### Helper class RU comes with a handy method to generate sequence ID:
> *   nextSequenceSymbol: function(symbol, upcase)
> > * if input is integer, return integer + 1;
> > * if input is letter, return next letter;
> > * if input is letter+integer, return  letter + next integer
> > * if input is letter_integer, return letter_next integer
> > * if input is letter^integer, return letter^next integer

### Path With Tips Ending.
it is common for a line to have a tip ending. 
![line with tips](https://user-images.githubusercontent.com/846322/169273174-3a293c5b-60be-4661-9182-e733ffca06c9.png)

    project.useBuiltinStyle('dark');  
      center = view.center;
      line1 = new Path.Line({ from: center,  to: center + [200,0]});   
      line1.strokeColor = 'orange';
      line1.fillColor = 'orange'; 
      line2 =  line1.clone();
      line2.setTips('circle'); 
      line3 = line1.clone();
      line3.setTips('star'); 
      line4 =  line1.clone();
      line4.setTips('polygon');
      ine5 =  line1.clone()
      line5.setTips('square'); 
      line6 =  line1.clone();
      line6.setTips('arrow');
      group = new Group(line1, line2, line3, line4, line5, line6);
      group.align(true, 25);
      group.position = view.center;
      Create({targets: group})

***
#### Make Line and PolyLine Draggable
![line-draggable](https://user-images.githubusercontent.com/846322/169286362-69c70483-666c-49ac-8798-8a59611d7614.gif)

    project.useBuiltinStyle('dark');   
           center = view.center;  
           line  = new Path.Line(center, center + [200,50]);  
           line.strokeColor = 'orange'; 
           line.strokeWidth = 3;
           line.setTips('circle');
           line.setVertexDraggable(true) 
            poly =  new Path.PolyLine({
                data:[20,50,30,10,40,100,30,90,80,50],
                closed:false
            }); 
            poly.position =  center + [300,50]; 
            poly.strokeColor = 'orange';
            poly.strokeWidth = 3;
            poly.setVertexDraggable(true) 
            Create({targets: [line, poly]})

### TwoStateButton
![buttons](https://user-images.githubusercontent.com/846322/169290884-ceddc1cc-44df-4d3f-8ede-775c329a7149.gif)

    project.useBuiltinStyle('dark');
       //create image from html img tag with id = image-a
       icon1 = new Raster('image-a'); 
       icon2 = new Raster('image-b'); 
         button = new  TwoStateButton({   
           state1_icon :  icon1,
            state2_icon:  icon2,
            state1_name: 'state 1',
           state2_name: 'state 2',
           click_func: function(state){
               console.log(state);
           },  
           toggle: true,
           fillColor: 'red',
           strokeColor: 'blue', 
         });     
           button2 = new  TwoStateButton({   
             state1_name: 'state 1',
            state2_name: 'state 2', 
            click_func: function(state){
                console.log(state);
            },  
            toggle: true,
            fillColor: 'red',
            strokeColor: 'blue', 
          });    
            button3 = new  TwoStateButton({   
             state1_name: 'state 1',
            state2_name: 'state 2',
            width: 100,
            height: 45,
            click_func: function(state){
                console.log(state);
            },  
            toggle: true,
            fillColor: 'red',
            strokeColor: 'blue', 
          });    
            button4 = new  TwoStateButton({   
              state1_name: 'state 1',
             state2_name: 'state 2', 
             click_func: function(state){
                 console.log(state);
             },  
             toggle: false,
             fillColor: 'red',
             strokeColor: 'blue', 
           });    
             button5 = new  TwoStateButton({   
              state1_name: 'state 1',
             state2_name: 'state 2', 
             click_func: function(state){
                 console.log(state);
             },  
             toggle: false, 
             fillColor: 'red',
             strokeColor: 'blue', 
           });    
           button5.disabled = true;
           group = new Group(button, button2, button3, button4, button5);
           group.align(false, 20)
           group.position = view.center
           Create({target: group})


***
### Tooltips
![tooltip](https://user-images.githubusercontent.com/846322/169345438-58f3ef98-9d51-4a80-87f4-3372721e6857.gif)

    project.useBuiltinStyle('dark');  
        center = view.center;  
        path1 = new Path.Star({
               center: center + [50, 100],
               points: 12,
               radius1: 10,
               radius2: 20,
               fillColor: 'color1', 
               tooltip: 'this is a tooltip.....',
               tooltip_type: 5
           });  
         path2 = new Path.Star({
            center: center +  [100, 100],
            points: 20,
            radius1: 10,
            radius2: 20,
            fillColor: 'color1',
            tooltip: 'this is a tooltip.....',
            tooltip_type: 11
        }); 
         path3 = new Path.Star({
            center: center +  [150, 100],
            points: 30,
            radius1: 10,
            radius2: 20,
            fillColor: 'white',
            tooltip: 'this is a tooltip.....',
            tooltip_type: 7
        }); 
         path4 = new Path.Star({
            center: center +  [200, 100],
            points: 25,
            radius1: 10,
            radius2: 20,
            fillColor: 'white',
            tooltip: 'this is a tooltip.....',
            tooltip_type: 8
        });  
        Create({target: [path1, path2, path3, path4]})
