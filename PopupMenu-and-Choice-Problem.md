### PopupMenu - register event handler  for each menu item.
![popupmenu-1](https://user-images.githubusercontent.com/846322/169350486-5c943739-e5bf-4619-ace5-d399483dd9ba.png)

    project.useBuiltinStyle('dark');  
       menu = new PopupMenu({ 
          keyColor: 'white', 
          keyTextColor: 'red', 
          borderColor: 'green',
          keyboardColor: 'pink', 
          margin:10,
          fontSize: 16,
        });  
       content = "menu -1 ";
        menu.addMenuTextItem(  content, function(){
            console.log( "hit one")
        });
       content2 = "menu item -2 xxxx ";
        menu.addMenuTextItem(  content2,  function(){
          console.log( "hit 2")
       });
      content3 = "menu item -3 ";
       menu.addMenuTextItem(  content3,  function(){
         console.log( "hit 3")
      }); 
      menu.position =  [300,300];
      Create({target: menu, duration:3})

### PopupMenu - Used as Choice Problem
we can combine PopupMenu with different scenes. animation will jump to different story line based on user's choice....

![popupmenu-2](https://user-images.githubusercontent.com/846322/169352201-ec11d744-8ef8-4851-a5ef-976d887f60f8.gif)

    project.useBuiltinStyle('dark');  
       menu = new PopupMenu( );  
        menu.addMenuItems('i am a problem',  ['i think so', 'maybe yes, maybe not', 'i will resolve u'] , function(msg){
             project.showMessage(msg)
        });  
      menu.position =  [300,300];
      Create({target: menu, duration:3})