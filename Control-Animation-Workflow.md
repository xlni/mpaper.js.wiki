reserved words to control animation workflow.
* Wait(second) //animation waits for [second] before resuming.
* Pause() //animation pauses here, until resume event is fired.

Example for Wait()
***
    project.useBuiltinStyle('dark');  
    Main();
          rect = new Path.Rectangle({
              position:  [400, 200],
              size: 100,  
              fillColor: 'blue'
          })
          Create( {target: rect, type: 'FadeIn', duration: 1} )   
          Wait(1) 
          Focus( { target: rect , color: 'white'}) ; 
          Wait(1) 
          Circumscribe( { target: rect , duration: 2, color: 'white'}) ; 
          Wait(1)
          ShowPassingFlash( { target: rect , tips: 'arrow',  duration: 1, color: 'white'}) ;   
          Wait(1)

          ApplyingWaves( { target: rect ,   duration: 2, color: 'white'}) ;   
          Wait(1)
 
    Uncreate( {target: rect, type: 'FadeOut', duration: 1} )   


***
![animation-wait](https://user-images.githubusercontent.com/846322/168768372-a232e2ac-0a13-4436-9dcf-ed16a3c5407f.gif)

*** 
example for Pause() 
***
    project.useBuiltinStyle('dark');  
    Main();
        rect = new Path.Rectangle({
            position:  [400, 200],
            size: 100,  
            fillColor: 'blue'
        }) 
        Create( {target: rect, type: 'FadeIn', duration: 1} )   
       
        rect.on('click', function(){
            //user clicks the rectangle to resume animation
            resumeAnimation( );
        }) 
    //animation paused at here, Focus() will not be called until animation is resumed.  
    Pause()  
    Focus( { target: rect , color: 'white'}) ; 
 
***
![animation-pause](https://user-images.githubusercontent.com/846322/168775305-a59b5707-e0f4-4d8a-8953-34125e744ea7.gif)

