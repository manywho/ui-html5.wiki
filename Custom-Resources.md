The ManyWho UI framework supports loading custom resources after the ManyWho framework has loaded. This mechanism must be used when loading
resources that depend on the ManyWho framework e.g. custom components. 

For any other resources you can just add them to the player HTML as normal e.g. `<script>` or `<link>` tags.

## Loading custom javascript and stylesheets

```javascript
var manywho = {
    // customResources property in the HTML5 player HTML accepts an array of resource urls
    customResources: ['https://example.com/example.js', 'https://example.com/example.css']
    ...
}
```