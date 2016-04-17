1. [Download](https://github.com/kapilgarg1996/site-toolbox/releases/tag/2.0) the toolbox. You can download the minified version also.

2. If you want to use toolbox in an AMD module then just add it as a dependency.
```javascript
define(['toolbox-build'], function(Toolbox){
    //Now you can use Toolbox here.
}) ;
```
3. If you want to use it in a webpage as a standalone script then just include it in the webpage and `Toolbox` will be available as a browser global.
```javascript
<script src='toolbox-build.js'></script>
<script>
//Now you can use Toolbox here.
</script>
```