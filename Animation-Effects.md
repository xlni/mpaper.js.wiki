### Here are some builtin UI effects for emphasis/indication.
* Focus(options, offset)
* Indicate(options, offset)
* Flash(options, offset)
* Circumscribe(options, offset)
* ShowPassingFlash(options, offset)
* Homotopy(options, offset)
* ApplyingWaves(options, offset)
* MorphingTo(options, offset)

As we use Anime.js for controlling animation process, we can directly invoke Anime.js API by using:
* PlayCode(options, offset)
* Anime(options, offset)

***
    project.useBuiltinStyle('dark');  

     rect = new Path.Rectangle({
         position:  [400, 200],
         size: 100,  
         fillColor: 'blue'
     })
     Create( {target: rect, type: 'FadeIn', duration: 1} )   
     Wait(1) 
     Focus( { target: rect , color: 'white'}) ; 
     Wait(1) 
     Circumscribe( { target: rect , duration: 2, color: 'red'}) ; 
     Wait(1)
     ShowPassingFlash( { target: rect , tips: 'arrow',  duration: 1, color: 'white'}) ;   
     Wait(1)

     ApplyingWaves( { target: rect ,   duration: 2, color: 'white'}) ;   
     Wait(1)

    Uncreate( {target: rect, type: 'FadeOut', duration: 1} )  

***
![indicate](https://user-images.githubusercontent.com/846322/168835849-ff8f40bf-2323-4679-91aa-cfa71e353140.gif)


***
####Indicate API
* Indicate({target: object, times: number})
'times' is number of times object flashes. if times == 0 or times is not provided, it means flash forever

####Flash API
* Flash({ target: object, times: number, color_array: [ colors ]}  );
if color_array is not provided, Flash changes object's opacity.

***

    project.useBuiltinStyle('dark');  
      obj = new LabeledDot({
       position:   [400, 200],
       fillColor: 'red',
       strokeColor: 'blue', 
       fontSize: 20,
       bgColor:'pink',
       borderColor:'green',
       corner:5,
       borderWidth:1,
       padding:5,
       content: 'X'
    });
    Create({target :obj})
     //flash 3 times
    Indicate({target: obj, times:3});
   
     obj2 =   obj.clone();
     obj2.useNextSymbol()
     obj2.position = [600,200]
     Create({target :obj2})
     //flash forever
     Indicate({target: obj2 });
  

      obj3 = obj2.clone();
     obj3.useNextSymbol()
     obj3.position = [400,400]
     Create({target :obj3})
     //change color 3 times 
     Flash({ target: obj3, times:3, color_array:  ['blue', 'green']}  );

***
![indicate2](https://user-images.githubusercontent.com/846322/168839989-6a1d1f71-e22c-4644-9110-e6ae1cd09a41.gif)

###ApplyWave() API (from Manim project)
*    target: ..
*    direction:   optional, default UP,
*    amplitude:  optional, default 0.2,  The distance points of the shape get shifted  
*    wave_func:  optional, default  smooth,  The function defining the shape of one wave flank.
*    time_width: optional, default 100, The length of the wave relative to the width of the  object.
*    ripples:    optional default 1 in manima,   The number of ripples of the wave 
*    duration:   optional, default 2.

    project.useBuiltinStyle('dark');
    input =   ' P(E) = {n \\choose k} p^k (1-p)^{ n-k } ';
    item = new Path.Tex({
         content : input,
         scale: 20,
         position: view.center
    })
    Create( {target: item, type: 'FadeIn', duration: 1} )     
    Wait(1);
    ApplyingWaves( { target: item , amplitude: 50, ripples: 3 }) ;   


***

![applywaves](https://user-images.githubusercontent.com/846322/168843222-398e1e8b-cbcd-41dc-acf5-133404a6a7c9.gif)

