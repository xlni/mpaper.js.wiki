    <head>
    <style> 
        canvas[resize] {
            width: 100%;
            height: 100%; 
        }
        </style>
        <script type="text/javascript" src="../../dist/mpaper-full.min.js"></script>
        <script type="text/paperscript" canvas="canvas">
           
          /** mpaper.js code goes here.....  **/
           
        </script>
    </head>
    <body>
    <canvas id='canvas' resize></canvas>
    </body> 

***
your mapper.js code is arranged into several sections:
***

    /**  
       section before Main, used for global setup,   onFrame, onMouseXXX events handlers are 
        defined here 
    **/
    Main();   
   
    /** code for main scene goes here ... **/

    Scene( 'scene-A' );
    /** code for a scene named 'scene-A' 

    Scene( 'second-life');
    /** code for a scene named 'second-life'  


***
1. Animation starts in Main() scene, or main timeline. we can think a scene as a timeline or storyline.
2. if your code does not specify Main(), mpaper will automatically insert 'Main()' at top of the code. Scene() is also optional, you dont need it as long as you do not use additional scenes.
3. section before Main is used for global setup,  global level events handlers(onFrame, onMouseXXX...) are defined here 



