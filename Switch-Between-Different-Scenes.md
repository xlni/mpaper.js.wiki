A scene is a story line or timeline, a project has a default scene named 'main'. Jumping between different story lines make animation more interactive. for example, a multiple choice problem is provided in main story line; animation workflow can jump to different story lines based on user's choice. 
### switch among different scenes:
1. enterScene( scene-name ) //bring up a new scene
2. leaveScene( option ) //close current scene
> option is optional, when provided, option = `{resumeOnClose: true}`. `resumeOnClose` is a flag to determine whether the original story line would resume animation or not.

### code structure:

    Main();
    Scene( scene-name );
    Scene( scene-name );

### Mutlipe Scenes Example

    project.useBuiltinStyle('dark');  
    rect = new Path.Rectangle({ 
        size: 50,  
        fillColor: 'blue'
    });
    rect2 = rect.clone();
    rect3 = rect.clone();
    rect4 = rect.clone();
    group = new Group(rect, rect2, rect3, rect4 );
    group.align(false, 30);
    group.position = [300,300]

    Create( {target: group, type: 'FadeIn', duration: 1} )   
    Wait(1)

    Focus( { target: rect , color: 'white'}) ; 
    Wait(1)

    rect4.on('click', function(){
        enterScene( 'story-1' );
    })
    Pause();
    Circumscribe( { target: rect , duration: 3, color: 'white'}) ; 
    
    Scene('story-1')
     circle = new Path.Circle({ 
        radius: 50,  
        fillColor: 'blue'
    })
    circle2 = circle.clone();
    circle3 = circle.clone();
    circle4 = circle.clone();
    group2 = new Group(circle, circle2, circle3, circle4 );
    group2.align(false, 30);
    group2.position = [300,400]

    Create( {target: group2, type: 'FadeIn', duration: 1} )   
    Wait(1)

     Focus( { target: group2 , color: 'white'}) ; 
     Wait(1)

     circle4.on('click', function(){ 
        leaveScene({resumeOnClose: true});
       });
 
***
![multiple-scenes](https://user-images.githubusercontent.com/846322/168854607-8d478d47-b749-4f98-b890-71fb0f30f8a5.gif)

### Mutlipe Scenes with setup  Example
if we want to show some transition UI effect when do scene changes, we use reserved word `End_Scene_Setup`. the code between `Scene()` and `End_Scene_Setup()` will be used to build up transition background. 
code within this block should not include animation code.
 
    Scene('story-1')
        circle = new Path.Circle({ 
            radius: 50,  
            fillColor: 'red'
        })
        circle2 = circle.clone();
        circle3 = circle.clone();
        circle4 = circle.clone();
        group2 = new Group(circle, circle2, circle3, circle4 );
        group2.align(false, 30);
        group2.position = [600,400]
     End_Scene_Setup({ type: 'FadeIn' });

### Multiple Scenes with Different Screen Size Example
We can specify width and height of scene, position and background color of scene. scene name is a required field.

    Scene( { name: 'story-1',  
       width: 600, height: 600, position: [400,400], fillColor:'red',  
    })
