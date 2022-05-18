Anime.js is a powerful and popular javascript animation library. here is [Anime.js' document](https://animejs.com/documentation/)

mpaper's animation api follows anime.js's design. you can also invoke anime.js directly through `Anime()` .

The API pattern is 

    ({
       targets: 
       easing: 
       duration:
       ...
    }, offset)

### easing [see animejs for detail](https://animejs.com/documentation/#linearEasing)
default value is 'linear'
> * **linear   **:Does not apply any easing timing to your animation. Usefull for opacity and colors transitions.
> *  **PENNER'S FUNCTIONS**  :  'ease' +  'In|Out|InOut|OutIn' + 'Quad|Cubic|Quart|Quint|Sine|Expo|Circ|Back|Bounce'
  there are 4*9 = 36 type of penner functions.
> * **CUBIC BÉZIER CURVE**  :   cubicBezier(x1, y1, x2, y2).
> * **Spring physics based easing**   'spring(mass, stiffness, damping, velocity)'
> > *  The duration of a spring animation is defined by the spring parameters. The animation duration parameter will not be taken into account.
> > >            |  PARAMETER	| DEFAULT	| MIN    |	MAX |
> > >            | :----:       |:----:         | :----: | :----:   |
> > >            | Mass	        |  1	        | 0	 |100       |
> > >            | Stiffness	| 100	        | 0	 |100       |
> > >            | Damping	|    10 	| 0	 |100       |
> > >            |  Velocity	| 0	        | 0	 | 10       |
> * **Elastic easing**        easeOutElastic(amplitude, period)    'easeInElastic'	'easeOutElastic'	'easeInOutElastic'	'easeOutInElastic'
> > * _Amplitude_	  default: 1, value-range:	[1	  10]	
> > * _Controls_ the overshoot of the curve. The larger this number, the more overshoot there is.
> > * _Period_	  default: .5 value-range: [0.1	  2]  	Controls how many times the curve goes back and forth. The smaller this number, the more times the curtain goes back and forth.
> *  **STEPS**   'steps(numberOfSteps)'
> * **CUSTOM EASING FUNCTION**   A custom easing function must be returned by function based value.
                   
### timeline offset [see animejs for detail](https://animejs.com/documentation/#timelineOffsets)
``Time offsets can be specified with a second optional parameter using the timeline .add() function. It defines when a animation starts in the timeline, if no offset is specifed, the animation will starts after the previous animation ends.
An offset can be relative to the last animation or absolute to the whole timeline.``
 
    |TYPE | OFFSET  | EXAMPLE | INFOS |
    |String | '+='  |  '+=200'| Starts 200ms after the previous animation ends|
    |String | '-='  |  '-=200'| Starts 200ms before the previous animation ends|
    |Number | Number|  100    |Starts at 100ms, reagardless of the animtion position in the timeline|

> * if offset is a number, it defines when animation starts in the timeline. (absolute value)
> * if offset is undefined, it means animation starts after the previous animation ends. 
> * mpaper introduces an additional operation '==' (without number). it means animation starts at the same time as the previous animation.

### example to use delay property
![animation-stagging](https://user-images.githubusercontent.com/846322/168971923-36b6a0b4-2591-4e84-9414-8c77659bf90f.gif)

    project.useBuiltinStyle('dark');  
      objs = []; 
      for(var i = 0; i < 10; i++){
         for( var j = 0; j < 5; j++ ){
            objs.push( new Path.Circle({
                  center: [100 + i*50, 100+j*50],
                  radius: 10,
                  fillColor: 'red',
                  strokeColor: 'red'
            }))
         }
      } 
      Wait(1); 
     Play({
          targets: objs,
          position: '+=[100,100]',
          duration: 3,
          easing: 'easeOutElastic(1, .5)',   
          delay:  stagger(0.1),
     })

> * stagger is from anime.js, Staggering allows you to animate multiple elements with [follow through and overlapping action](https://en.wikipedia.org/wiki/Follow_through_and_overlapping_action)

### Using Custom Position Function
mpaper adds an custom position function to anime.js. positionFunc should be used with position.

![animation-position](https://user-images.githubusercontent.com/846322/168979938-732aca40-d5e2-4f54-ab86-a5001ac36179.gif)

    project.useBuiltinStyle('dark');  
       objs = new Path.Circle({ 
         center: [100,300],
          radius: 20,
          fillColor: 'red',
          strokeColor: 'red'
      });
     Create(   {targets: objs, type: 'FadeIn', duration: 1} )   
      Play({
            targets: objs,
            position:   [400,300] ,
            positionFunc :  function(from, to, curpos, easing){
               return new Point(curpos.x , 
                                curpos.y+ Math.sin( Math.PI*2 *easing ) * 100 * (1-easing)  );
            },
            duration: 2,  
      })

### Use One-Time event 
mpaper added one-time event to anime.js. eventFunc and eventFuncParams. eventFuncParams is optional and will be passed to eventFunc() when called.

    obj = {
         x : 1,
         y: 2,
         acall: function(e){
            console.log(e + "...1..")
         }, 
      }
     Play({
         targets: obj,
         eventFunc: obj.acall,
         eventFuncParams: 'an parameter to use'
      })

### Use Custom Progress Function
mpaper added custom progress function to anime.js. it provide a way to receive animation heartbeat from anime.

    obj2 = {
         x : 1,
         y: 2,
         acall: function(e){
            console.log("..."+ e + "...2..")
         },
         progress: function(e){
            console.log("..." + e + "....p2.")
         }
      }
      Play({
         targets: obj2 , 
         progressFunc: 'progress', 
      })

