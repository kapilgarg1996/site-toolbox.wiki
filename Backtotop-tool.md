`backtotop` is a simple independent tool which provides a basic but useful button on your webpage which brings the user back to top. Its independent because it does not depend on jquery or other library.

## Configuration

* **container** : It specifies the scrollable `div` of your page. If you does not provide a container then the whole browser window is considered to be the container in which case the button will be added to you whole website instead of a section.

* **target** : You can set the target element to which the user will be scrolled to after hitting the backtotop button. But remember that the backtotop button takes the user upward so if user is above target then hitting the button will do nothing. Default target is the container itself. So by default, user will be brought to top of the container.

* **visibleTarget** : visibleTarget tells when should be the button made visible. If the visible target is in the container boundaries then the button will be shown. By default the button is shown when user has scrolled the height of the container.

* **size** : There are 3 size variations ` 'small', 'large' 'normal' `. Default is 'normal'

* **position** : Four positions are available to set the button `'top-right' 'bottom-right' 'top-left' 'bottom-left'`. Default is 'bottom-right'

* **icon** : By default the icon of the button is a caret-symbol. You can specify your own icon also which can be any html element. Just make sure the size does not exceed the button size.

* **speed** : This controls the scrolling speed. There are 3 available choices `'normal' 'fast' 'slow'`. By default the speed is normal. 

* **className** : Ultimately, you have the full control over the button design, so you can design it by supplying the class names to this setting.


###### In code

```javascript
var button_config = {
    container : my_container,
    target : my_target,
    visibleTarget : my_visibleTarget,
    size : 'normal',
    position : 'bottom-right',
    className : 'class1 class2 class3',
    speed : 'fast'
} ;
var button = Toolbox.addTool('tool1', 'backtotop', button_config) ;
```

**OR**
If you want this button for your whole webpage then do nothing and create it with defaults.

```javascript
var button = Toolbox.addTool('tool1', 'backtotop') ;
```


__Note : Make sure you supply the html elements as the jquery objects for them. For example : to supply `container` argument, pass my container as `$('#container-id')`__