### Simple Plain Text

![styletext-1](https://user-images.githubusercontent.com/846322/169045281-0c3a0af7-e348-4e06-97d7-d1adb0ff5496.png)

    text1 = new StyledText({
           fillColor: 'red',
            strokeColor: 'blue', 
            fontSize: 20,
            content: 'AAAA AAA AAA AAA'
        });

        text2 = new StyledText({ 
            fillColor: 'color1',
            strokeColor: 'color1', 
            fontSize: 20,
            content: 'de fg hi jk lnm', 
            r9textstyle :  [{"ry": 1, "rh": 30, "start": 0, "end": 2 },{"b": 1, "stroke": "rgba(255, 59,0, 1.0)", "ry": 1, "rh": 30, "start": 3, "end": 4 },{"ry": 1, "rh": 30, "start": 5, "end": 8 },{"stroke": "rgba(0, 76,227, 1.0)", "ry": 1, "rh": 30, "start": 9, "end": 10 },{"ry": 1, "rh": 30, "start": 11, "end": 14 }]
          });
         text3 = new StyledText({ 
            fillColor: 'red',
            strokeColor: 'blue', 
            fontSize: 20,
            bgColor:'pink',
            borderColor:'green',
            corner:5,
            borderWidth:1,
            textXOffset:10,
            textYOffset:3,
            content: 'text with background border color  ,corner-5'
        });
       
        text4 = new StyledText({ 
            fillColor: 'black',
            strokeColor: 'black', 
            bgColor:'pink',
            borderColor:'green',
            corner:5, 
            textXOffset:10,
            textYOffset:3,
            fontSize: 20,
            content: 'de fg hi jk lnm', 
            r9textstyle :  [{"ry": 1, "rh": 30, "start": 0, "end": 2 },{"b": 1, "stroke": "rgba(255, 59,0, 1.0)", "ry": 1, "rh": 30, "start": 3, "end": 4 },{"ry": 1, "rh": 30, "start": 5, "end": 8 },{"stroke": "rgba(0, 76,227, 1.0)", "ry": 1, "rh": 30, "start": 9, "end": 10 },{"ry": 1, "rh": 30, "start": 11, "end": 14 }]
          });

          group = new Group(text1, text2, text3, text4)
          group.align(true, 30)

          Create({target: group})

### Common Animations
> * animType
> > * static 
> > * writing
> > * rewriting
> > * underline
> > * manim
 
![styletext-animation](https://user-images.githubusercontent.com/846322/169050688-f830abed-6603-44f9-bbc5-5fb1d732c90e.gif)

    text = new StyledText({
            position: view.center + [0, -200],
            fillColor: 'red',
            strokeColor: 'blue', 
            fontSize: 20, 
            content: 'anim type-1 writing ..Two roads diverged in a yellow wood,And sorry I ...'
        });
         text2 = new StyledText({
            position: view.center + [0, -150],
            fillColor: 'red',
            strokeColor: 'blue', 
            fontSize: 20, 
            content: 'anim type-2 rewrite Two roads diverged in a yellow wood,And sorry I ...'
        });
         text3 = new StyledText({
            position: view.center + [0, -100],
            fillColor: 'red',
            strokeColor: 'blue', 
            fontSize: 20, 
            content: 'anim type-3 underline Two roads diverged in a yellow wood,And sorry I ... '
        });
         text4 = new StyledText({
            position: view.center + [0, -50],
            fillColor: 'red',
            strokeColor: 'blue', 
            fontSize: 20, 
            content: 'anim type-4 karaoka  Two roads diverged in a yellow wood,And sorry I  could not travel both...'
        });
         text5 = new StyledText({
            position: view.center + [0, -0],
            fillColor: 'red',
            strokeColor: 'blue', 
            fontSize: 20, 
            content: 'anim type-5 manim Two roads diverged in a yellow wood,And sorry I... '
        });
 
        Create({target: text, type: 'Text', animType:'writing', duration:3.0});
        Create({target: text2, type: 'Text', animType:'rewriting', duration:3.0});
        Create({target: text3, type: 'Text', animType:'underline', duration:3.0});
        Create({target: text4, type: 'Text' , animType:'karaoka', duration:3.0});
        Create({target: text5, type: 'Text', animType:'manim', duration:3.0}); 
