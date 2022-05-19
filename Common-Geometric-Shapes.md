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
Helper class RU comes with a handy method to generate sequence ID:
> *   nextSequenceSymbol: function(symbol, upcase)
> > * if input is integer, return integer + 1;
> > * if input is letter, return next letter;
> > * if input is letter+integer, return  letter + next integer
> > * if input is letter_integer, return letter_next integer
> > * if input is letter^integer, return letter^next integer


