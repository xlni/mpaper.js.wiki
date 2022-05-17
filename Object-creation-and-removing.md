reserved words for object creation and removing.
1. Create(options)
2. Uncreate(options).

In paper.js, when an object is created ,it will be automatically added to view (visible). This default behavior is controlled by a global setting:
`paper.settings.insertItems = true;`
In mpaper, we revert this behavior by setting ` mpaper.settings.insertItems = false;`
so we need to explicitly add(create) and remove(uncreate) object to the view. 

    //create an rectangle
    rect = new Path.Rectangle({
            position:  [400, 200],
            size: 200,  
            fillColor: 'blue'
        })
    //add rect to view to make it visible
    Create( {target: rect} )  
    //later on, we remove it from view
    Uncreate( {target: rect} )  

***
If paper.js' default behavior is preferred,  you need to put `paper.settings.insertItems = true;` at the top of the code.

***
##Create API
Create(options, offset, doneCallback)
* options: an plain js object, valid fields includes:
> * target(s) :  an object or a list of objects.
> * easing : (optional) animation easing type, default value is 'linear'. See [Anime API](https://github.com/xlni/mpaper.js/wiki/Use-Anime.js-API) for more details.
> * duration :  (optional) animation duration in seconds, default value is 1
> * type :  (optional)creation ui type. default value is 'FadeIn'
> > > * ShowCreation                           
> > > * DrawBorderThenFill
> > > * Write
> > > * FadeIn
> > > * FadeInFromLarge                          
> > > > * scale: scale level.
> > > * SpinInFromNothing
> > > * GrowFromEdge                             
> > > > * direction: ???
> > > * GrowFromCenter
> > > * GrowFromPoint                           
> > > > * point:   location
> > > * FadeInFromUp
> > > * FadeInFromDown
> > > * FadeInFromLeft
> > > * FadeInFromRight
> > > * FadeInFromPoint      
> > > > * point:  location.
> > > * ReplacementTransform                
> > > > * to_target: obj
> > > * TransformFromCopy              
> > > > * to_target: obj
> > > * GrowArrow                            
> > > * Text                               
> > > > * animType : additional type   
> > > * Flip
> > > * CurlRight 
> > > * CurlRight 
> > > * CurlDown 
> > > * ImageEffect   
> > > > * effect:
> > > > > * in_situ
> > > > > * box_random
> > > > > * box_tlbr 
> > > > > * box_ltr
> > > > > * box_rtl
> > > > > * box_ttb
> > > > > * box_btt
> > > > > * blinder_h
> > > > > * blinder_v
> > > > > * random
> > > > > * particle
> > > > > * winding
> > > > > * none
> > > > > * delay
> > > > > * flipboard
> > > > > * page_turn        
* offset: (optional) specify animation time on timeline, default value is 'undefined'. See [Anime API](https://github.com/xlni/mpaper.js/wiki/Use-Anime.js-API) for more details.
> * undefined : animation start when last animation is done.
> * number :  absolute value (in seconds) for animation starting time in the timeline
> * "+=|-=|*=|/=|"+ number :  relative value to the last animation end.
> * "==":  means start at the same time as last added animation.
* doneCallback :  (optional). call back when the animation is done. 
***
 
##UnCreate API
Uncreate(options, offset, doneCallback)
* options: an plain js object, valid fields includes:
> * target(s) :  an object or a list of objects.
> * easing : (optional) animation easing type, default value is 'linear'. See [Anime API](https://github.com/xlni/mpaper.js/wiki/Use-Anime.js-API) for more details.
> * duration :  (optional) animation duration in seconds, default value is 1
> * type :  (optional)uncreate ui type. default value is 'FadeOut'
> > * FadeOut
> > * Unwrite
> > * Uncreate
> > * DisappearToCenter
> > * DisappearToPoint
> > > * point
> > * SpinInToNothing
> > * FadeOutToLarge
> > * FadeOutToPoint
> > > * point
> > * FadeOutToUp
> > * FadeOutToDown
> > * FadeOutToLeft
> > * FadeOutToRight
> > * ImageEffect  (see Create() above for image effect detail)
* offset: (optional) specify animation time on timeline, default value is 'undefined'. See [Anime API](https://github.com/xlni/mpaper.js/wiki/Use-Anime.js-API) for more details.
> * undefined : animation start when last animation is done.
> * number :  absolute value (in seconds) for animation starting time in the timeline
> * "+=|-=|*=|/=|"+ number :  relative value to the last animation end.
> * "==":  means start at the same time as last added animation.
* doneCallback :  (optional). call back when the animation is done. 


***
##example

    project.useBuiltinStyle('dark');  
      var s = [];
      s[0] = 'ShowCreation';                           
      s[1] = 'DrawBorderThenFill';
      s[2] = 'Write';
      s[3] = 'FadeIn';
      s[4] = 'FadeInFromLarge';                   //       scale: scale level.
      s[5] = 'SpinInFromNothing';
      s[6] = 'GrowFromEdge';                         //    direction: ???
      s[7] = 'GrowFromCenter';
      s[8 ] = 'GrowFromPoint';                     //       point:   location
      s[9] = 'FadeInFromUp';
      s[10] = 'FadeInFromDown';
      s[11] = 'FadeInFromLeft';
      s[12] = 'FadeInFromRight';
      s[13] = 'FadeInFromPoint';                     //    point:  location.
      s[14] = 'ReplacementTransform';
      s[15] = 'TransformFromCopy';
      s[16] = 'GrowArrow';                            //   ONLY for Text
      s[17] = 'AddTextLetterByLetter';                //   ONLY for Text
      s[18] = 'Flip'; 
      s[19] = 'CurlRight'; 
      s[20] = 'CurlDown'; 
      s[21] = 'ImageEffect';  
 
      center = view.center; 
      to_target1 =  new Path.Star({
            center: [600,200], 
            points: 10,
            radius1: 30,
            radius2: 60,
            fillColor: 'blue', 
            strokeColor: 'green'
      });
      to_target1.fillColor = 'orange';
      to_target1.visible = false;
      to_target2 =  new Path.Star({
        center: [600,400], 
        points: 10,
        radius1: 30,
        radius2: 60,
        fillColor: 'blue', 
        strokeColor: 'green'
      });
      to_target2.fillColor = 'orange';
      to_target2.visible = false;
  
      for(var i = 0; i < 5; i++){
           for(var j = 0; j < 5; j++){
               var pos = i * 5 + j;
               if( pos  >21 ) break;
               var circle = new Path.Star({
                    center: [200 + 100* i, 200 + 100*j ], 
                    points: 3+ pos,
                    radius1: 20,
                    radius2: 50,
                    fillColor: 'red', 
                    strokeColor: 'blue'
			   })  ; 
                var param = { type: s[ pos ], duration:1 }
                if( s[ pos ] == 'FadeInFromPoint' )  param.point = center;
                if( s[ pos ] == 'GrowFromPoint' )  param.point = center;
                if( s[ pos ] == 'GrowFromEdge' )  param.direction = 'UP';
                if( s[ pos ] == 'ReplacementTransform' ) {
                    param.to_target = to_target1; 
                    param.duration = 1;
                } 
                if( s[ pos ] == 'TransformFromCopy' ){
                    param.to_target = to_target2;
                    param.duration = 1; 
                }   
                param.targets = circle;
                //UpperCase 'Create' must be at top level, lowercase 'create' is used within code blocks.
                create(param);
           }
    } 

***
![create](https://user-images.githubusercontent.com/846322/168831004-66293e26-e0b1-4fef-8496-44a7a8339521.gif)