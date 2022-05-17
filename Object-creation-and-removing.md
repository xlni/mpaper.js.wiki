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
###Create API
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
###UnCreate API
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