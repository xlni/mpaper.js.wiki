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

![sprite-1](https://user-images.githubusercontent.com/846322/168962224-5fc86aa7-61e3-4658-a942-f0bfa585f47d.gif)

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
             state1_name: '一直很安静', 
             click_func: function(state){
                sprite.setAnimation('idle')
             },   
           });   
       button.position  = [200,200];

       Create({target: button});

       button = new  TwoStateButton({    
        state1_name: '偷着乐', 
        click_func: function(state){
            sprite.setAnimation('happy')
        },   
       });   
       button.position  = [400,200];
       Create({target: button});

       button = new  TwoStateButton({    
        state1_name: '一闪而过的坏心情', 
        click_func: function(state){
            sprite.setAnimation('unhappy', true)
        },   
       });   
       button.position  = [600,200];
       Create({target: button});
 
## SVG Based Sprite