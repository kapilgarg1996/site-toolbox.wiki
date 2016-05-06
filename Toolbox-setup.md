1. [Download](https://github.com/kapilgarg1996/site-toolbox/releases/latest) the toolbox. Download both the `js` and `css` file.

__Assuming you save the js file as `toolbox.js`__

2. If you want to use toolbox in an AMD module then just add it as a dependency.
```javascript
define(['toolbox'], function(Toolbox){
    //Now you can use Toolbox here.
}) ;
```

3. If you want to use it in commonjs module then `require` it like a nomral module.
```javascript
var Toolbox = require('toolbox') ;
```

3. If you want to use it in a webpage as a standalone script then just include it in the webpage and `Toolbox` will be available as a browser global.
```javascript
<script src='toolbox.js'></script>
<script>
//Now you can use Toolbox here.
</script>
```