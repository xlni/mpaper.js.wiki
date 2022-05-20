The Sprite represents an animated object in a mpaper  project.
 * it can has several animation states
 * it can switch its animation between different states.

In mpaper, we support two types of Sprite: image based(Sprite) and svg based(SpriteSVG)

## Image Based Sprite
The following sprite object use a special image imageObj, it has three states(idle, unhappy, happy), current state is 'idle'.
Image imageObj is combination of a series of small images. when a state is defined, we need to specify positions and sizes of each small images used in this state. [x, y, width, height]

    sprite = new  Sprite({ 
                 image: imageObj, 
                 animation: 'idle',  //default state, or current state
                 animations: {
                    idle:  [ 172,0,86,86,258,0,86,86,344,0,86,86,430,0,86,86 ],
                    unhappy: [ 172,0,86,86, 0,0,86,86,86,0,86,86 ] ,  
                    happy: [ 516,0,86,86,602,0,86,86,688,0,86,86,774,0,86,86,860,0,86,86], 
                  }, 
                 frameRate: 5,  //animation speed.
                 frameIndex: 0
               }); 

![sprite-5](https://user-images.githubusercontent.com/846322/169424421-9907a230-288a-48c7-84c7-f01eb7b74d1a.gif)

***
Method used to switch animation state of Sprite:
 * sprite.setAnimation( state_name, one_time )
> * state_name : new animation state
> * one_time : (optional, default value is false) if state change is only for one animation loop, then sprite will return to current state.

***


    project.useBuiltinStyle('light');
     
        imageObj = document.getElementById("marilyn");
        
        sprite = new  Sprite({ 
                 image: imageObj, 
                 animation: 'idle', 
                 animations: {
                    idle:  [ 172,0,86,86,258,0,86,86,344,0,86,86,430,0,86,86 ],
                    unhappy: [ 172,0,86,86, 0,0,86,86,86,0,86,86 ] ,  
                    happy: [ 516,0,86,86,602,0,86,86,688,0,86,86,774,0,86,86,860,0,86,86], 
                  }, 
                 frameRate: 5,
                 frameIndex: 0
               }); 
        sprite.position = [400,400]

        Create({target: sprite});

        button = new  TwoStateButton({    
             state1_name: 'sound of silence', 
             click_func: function(state){
                sprite.setAnimation('idle')
             },   
           });   
       button.position  = [200,200];

       Create({target: button});

       button = new  TwoStateButton({    
        state1_name: 'life is rosy', 
        click_func: function(state){
            sprite.setAnimation('happy')
        },   
       });   
       button.position  = [400,200];
       Create({target: button});

       button = new  TwoStateButton({    
        state1_name: 'once upon a time bad mood', 
        click_func: function(state){
            sprite.setAnimation('unhappy', true)
        },   
       });   
       button.position  = [600,200];
       Create({target: button});
 
## SVG Based Sprite
Different from image-based Sprite, SpriteSVG use svg to define shape and animations.

![spritesvg-2](https://user-images.githubusercontent.com/846322/168984401-95fe705e-e533-4508-b32f-dcd9b7606176.gif)

    project.useBuiltinStyle('light'); 
          sprite = new  SpriteSVG({  
            position: view.center,
            animation: 'standing',
            state: '',
            states: {
                svg1 : {
                data:   'M 251.0,177.0 C 251.0,177.0,251.0,177.0,251.0,177.0 L 509.0,164.0 C 509.0,164.0,509.0,164.0,509.0,164.0  C 514.0,375.0,514.0,375.0,514.0,375.0 L 296.0,360.0 C 296.0,360.0,296.0,360.0,296.0,360.0 ', 
                },
                svg2 : {
                data: ' M251.0 177.0 C251.0 177.0 327.81528399999996 243.183726 391.0 240.0 L509.0 164.0 C509.0 164.0 609.72551 216.21652199999997 611.0 270.0 L514.0 375.0 C514.0 375.0 434.483296 438.02408 376.0 434.0 L296.0 360.0 C296.0 360.0 402.25489799999997 321.823066 402.0 292.0 C401.755098 263.346466 295.0 243.0 295.0 243.0', 
                }
            },
            animations: {
            standing: { 
                fromdata:  'svg1' ,
                todata:  'svg2' ,
                morphtime:  3.0,
                yoyo: true 
            },
            kicking:  { 
                fromdata:  'svg1' ,
                todata:  'svg2' ,
                morphtime: 3.0,
                yoyo:  false
            }        
            },
            fillColor: 'red',
            strokeColor: 'blue', 
        });   
       
        Create({target: sprite})