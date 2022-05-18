#### working with Latex:
StyledText is used for simple text content. For math symbols or formula, we need to use MathJax to generate content.
if we need to manipulate letters(such as editing and morphing),  an svg object is required. in this case, we can also use MathJax to transform letters into svg objects. 

first, we need to include two additional js libraries :

    \<script id="MathJax-script" async src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-svg.js"\><\/script\>
    \<script type="text/javascript" src="../../lib/mathjax-bridge.js"\><\/script\>

##### Path.Tex() is used to generate latex svg object.

    project.useBuiltinStyle('dark');
     input =   ' P(E) = {n \\choose k} p^k (1-p)^{ n-k } '; 
     item = new Path.Tex({
             content : input,
             scale: 20,
             position: view.center
      })
    Create( {target: item, type: 'FadeIn', duration: 1} )   

***
![latex-1](https://user-images.githubusercontent.com/846322/168939153-e5772b47-8e9a-4f8c-bebf-e2a3325a51f2.png)

##### If math is mixed with text, we use \$\$...\$\$ to specify latex

    item = new Path.Tex({
        content : 'This is rosy: $$P(E) = {n \\choose k} p^k (1-p)^{ n-k }$$',
        scale: 20,
        position: view.center
    })

***
![latex-2](https://user-images.githubusercontent.com/846322/168943268-d74d3bbf-b6d6-49c3-9e77-256483455762.png)

##### for pure text
    item = new Path.Text({
        content : '42 is a magic number',
        scale: 20,
        position: view.center
    })
#### Coloring latex content
`Formatter` class provides method to query latex content.
* getMathSymbol(latexObject,  letterToQuery, order)
> * latexObject represent a math form
> * letterToQuery a single letter used to query
> * order  the order of queried letter 
* getMathSymbolRange(latexObject, letters)
> * latexObject represent a math form
> * letters a set of letters used to query. 
* getMathSymbolRange(latexObject, options)
> * latexObject represent a math form
> * options a plain javascript object to specify query criteria
> > * start_char
> > * start_pos
> > * end_char
> > * end_pos 

![latex-3](https://user-images.githubusercontent.com/846322/168948258-d51bbdac-531b-48ec-a25b-1830ff5e6f10.png)

    project.useBuiltinStyle('dark');
    
      format = Formatter.instance; 
      input = 'this is an example latex with text  $$ x = {-b \\pm \\sqrt{b^2-4ac} \\over 2a} $$this is a test  ' ;  
    
      item =  new Path.Tex({
        content : input,
        scale: 20,
        position: view.center
      }) 
      item.position = [400,100];   
      Create({target: item}) 
      tt =  format.getMathSymbol(item, 'b', 2);
      if( tt ) { 
          tt.fillColor = 'red';
      }
      item2 = item.clone();
      item2.position = [400,200] 
      Create({target: item2})
      tt2 =  format.getMathSymbolRange(item2, 'ab' );
      if( tt2 ) {
        for(  i in tt2){
          tt2[i].fillColor = 'blue';
          tt2[i].strokeColor = 'blue';
        } 
      }
    
      item3 = item.clone();
      item3.position = [400,300];   
      Create({target: item3})

      tt3 =  format.getMathSymbolRange(item3,
                  { start_char: 'b', start_pos: 2, end_char: 'c', end_pos : 1} );
      if( tt3 ) {
        for(  i in tt3){
          tt3[i].fillColor = 'green';
          tt3[i].strokeColor = 'green';
        } 
      } 
      item4 = item.clone(); 
      item4.position = [400,400];   
      Create({target: item4})

      tt4 =  format.getMathSymbolRange(item4,
                  { start_char: 'b', start_pos: 2, end_char: 'c', end_pos : 1} );
      if( tt4 ) {
        for(  i in tt4){
          tt4[i].fillColor = 'green';
        } 
    }

