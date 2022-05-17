    <head>
    <style> 
        canvas[resize] {
            width: 100%;
            height: 100%; 
        }
        </style>
        <script type="text/javascript" src="../../dist/mpaper-full.min.js"></script>
        <script type="text/paperscript" canvas="canvas">
             project.useBuiltinStyle('dark');  
        Main() 
        text = new StyledText({ 
            fillColor: 'red',
            strokeColor: 'blue', 
            fontSize: 20,  
            bgColor:'pink',
            borderColor:'green',
            corner:5,
            borderWidth:1,
            textXOffset:10,
            textYOffset:3,
            content: 'Hello World'
        });
        text.position = view.center;

        Create( {target: text, type: 'GrowFromCenter', duration: 3})
        </script>
    </head>
    <body>
    <canvas id='canvas' resize></canvas>
    </body> 


***
![helloworld](https://user-images.githubusercontent.com/846322/168755944-86e68bdb-bb20-43f7-a3da-e5e306423711.gif)


