mpaper is based on paperjs, so please check [Paper.js' document for color](http://paperjs.org/reference/color/)

### Skin
mpaper introduced support of predefined styles. you can select one of predefined styles 'dark' or 'light'.

    project.useBuiltinStyle('dark')

within a predefined style: (dark for example)
*             sceneBgColor: 'rgba(0,0,0,1)',
*             strokeColor: 'rgba(255,255,255,1)',
*             fillColor: 'rgba( 255,255,255,1)',
*             pointColor: 'rgba( 255,0,0,1)',
*             textColor: 'rgba( 255,255,255,1)',
*             correctColor : 'rgba(0,173,0,1)',
*             wrongColor: 'rgba( 255,36,36,1)',
*             bgColor1: 'rgba( 80,179,226,0.5)',
*             bgColor2: 'rgba( 128,236,85,0.5)',
*             color1: 'rgba( 80,179,226,1)',
*             color2: 'rgba( 128,236,85,1)',
*             color3: 'rgba( 0,221,225,0.6)',

    project.getBuiltInColor('') 

method is used to query color from current used style.

you can use style's field names in the code directly. the advantage of doing this is that shape's color will changes when you select different style.

    objs = new Path.Circle({ 
         center: [100,300],
          radius: 20,
          fillColor: 'bgColor1',
          strokeColor: 'color1',
          strokeWidth: 4
      });
       Create(   {targets: objs, type: 'FadeIn', duration: 1} ) 

as we changed the style from `project.useBuiltinStyle('dark'); ` to `project.useBuiltinStyle('light'); `,  color style of circle changed too.

![bgcolor-1](https://user-images.githubusercontent.com/846322/168994096-dd7c6d6e-759d-4699-b7f0-882e3f1724f6.png) 
![bgcolor-2](https://user-images.githubusercontent.com/846322/168994156-31e21694-5b87-48ab-af61-1553bd2091b6.png)


