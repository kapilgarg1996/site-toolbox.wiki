Toolbox adds a new tool prefetcher which pre-fetches the web content through ajax requests and get it ready before user asks for it. This way you can provide a very rich experience to your users.The prefetcher API requires you to supply some required arguments and some optional arguments. Please note that you will supply jquery selection queries for html elements.

```javascript
Toolbox.addTool('tool_id', 'prefetcher', configuration) ;
```
Here the configuration is an object which configures the tool.
## configuration

* **container** : It specifies the container in which the fetched content will be shown. The default is the `body` in which case the body content will be replaced by the new content.

* **trigger (required)** : It specifies which html element will make the pre-fetched content to show. For eg. you can supply a button id and when the button will be clicked then the fetched content will be shown in the container.

* **url (required)** : It is the url from which the contents will be fetched. It is required in single page mode but not in multi-page mode. We'll see the multi-page mode soon.

* **target** : It specifies the specific html element which you want to extract from the fetched content. For example, suppose you provide the url for a web page but you only want a div of it then you can specify the div by supplying the jqyery selector to the target argument. The default target is `body`

* **timeout** : It denotes the time after which the tool will fallback to normal loading. In case there is network failure, ajax failure or anything that takes more than timeout value then the supplied url will be loaded normally. The default value is `10 seconds`

* **loader** : In case the contents are being fetched and the user activates the trigger then a loading screen will appear which will last until the timeout or the contents are fetched whichever happens first. If you want to disable this then you can turn this off by supplying `false` to this argument. Default is `true`

**In code**
```html
<div id='container'>
Original Content
</div>
<button id='button'>Change Content</button>
```

```javascript
var config = {
    url : 'https://someurl.com',
    trigger : '#button',
    container : '#container',
    target : '#target-div',
    timeout : 20,
    loader : false
};
var prefetch1 = Toolbox.addTool('prefetch1', 'prefetcher', config) ;
```

### Multi-page mode

`prefetcher` supports a special mode which is multipage mode in which you can link the pages and you won't have to create a new tool for each page. Multipaging works by setting a new argument `multipage` to `true`. In this case you don't supply the `url` argument. In this case you supply the url by adding a `data-toolbox-url` attribute to the trigger element.

```javascript
var config = {
    target : '#button',
    container : '#container',
    target : '#target-div',
    timeout : 20,
    loader : false,
    multipage : true
} ;
var prefetch2 = Toolbox.addTool('prefetch2', 'prefetcher', config) ;
```

Lets see how the html looks.

**Page 1**
```html
<div id='container'>
<p>Some contents on page 1</p>
<button id='button' data-toolbox-url='/page2.html'>Change Page</button>
</div>
```

__Note that this time the button element is inside the container, so that this button url works for page 1 only. When container contents will be replaced by page2 contents then a new button with a different url will come__

**Page 2**
```html
<div id='container'>
<p>Some contents on page 2</p>
<button id='button' data-toolbox-url='/page3.html'>Change Page</button>
</div>
```

**Page 3**
```html
<div id='container'>
<p>Some contents on page 3</p>
<button id='button' data-toolbox-url='/page4.html'>Change Page</button>
</div>
```

So this way, when page 1 trigger button will activate then page 2 contents will be placed in the container. Page 2 container contains a new button with a different url, so that becomes the new url for `prefetcher` and it will start loading that. This goes on and you get interleaved pages which are loaded with ajax without any lag.

### Things to notice

* Prefetcher does not behave as a navigator so it does not alter browsers history and does not change the urls. If you want a fully ajaxify website in which everything loads via ajax and url changes then you should consider this library [Ajaxify](https://github.com/arvgta/ajaxify)

* Prefetcher works best if you create it as soon as the dom is loaded. Don't wait for the whole page to load and  for every image to load. As soon as the dom is loaded fire the prefetcher. So include it in `$(document).ready()`. As soon as you add this tool to toolbox with correct configuration, it will start loading the page.

* There are a lot of scenarios in which prefetcher can prove to be useful such as images gallery, series of tutorials, advertisements etc.