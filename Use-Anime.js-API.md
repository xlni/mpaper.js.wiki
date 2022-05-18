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

