A UI component consists of at least one [React](https://facebook.github.io/react/) component and potentially some optional CSS.

### Basic Container

```javascript
var myContainer = React.createClass({
 
    render: function () {

        // Get any child containers & components that need to be displayed in this container
        var children = manywho.model.getChildren(this.props.id, this.props.flowKey);
  
        // The UI framework will handle displaying the label, outcomes & the collapse / expand toggle button, custom containers only need to be concerned about
        // rendering their children. this.props.children will be populated when being rendered at design time in the page layout editor
        return React.DOM.div({ className: "clearfix" }, (this.props.children || manywho.component.getChildComponents(children, this.props.id, this.props.flowKey)) });
 
    }
 
});

// (Required) Register this container with the framework so it can be found later in the rendering cycle
manywho.component.registerContainer('container_name', myContainer);
 
// (Optional) Register this container in the styling framework so that child items can have classes applied based on the parent container
manywho.styling.registerContainer('container_name', function (item, container) {      
    return [];
});
```

### Basic Component

```javascript
var myComponent = React.createClass({
 
    handleChange: function (e) {
 
        // Sync the state of this component into the state store, this will then be sent back to ManyWho
        manywho.state.setComponent(this.props.id, { contentValue: e.target.value }, this.props.flowKey, true);          
        
        // Re-sync with ManyWho if this component hasEvents = true, also re-render the component
        manywho.component.handleEvent(this, manywho.model.getComponent(this.props.id, this.props.flowKey), this.props.flowKey); 
 
    },
 
    render: function () {
 
        // Get the basic info about this component e.g. id, name, etc
        var model = manywho.model.getComponent(this.props.id, this.props.flowKey);
        
        // Get the local state for this component. Local state will be synced with ManyWho, this.state will not be synced.
        var state = manywho.state.getComponent(this.props.id, this.props.flowKey);
        
        // Get the classes that should be applied to this component e.g. mw-component-name
        var classes = manywho.styling.getClasses(this.props.parentId, this.props.id, 'component_name', this.props.flowKey);
 
        return React.DOM.input({ value: state.contentValue, onChange: this.handleChange}, null);
 
    }
 
});

// (Required) Register this component with the framework so it can be found later in the rendering cycle. This component has been
// registered with an alias of 'input', this component will be used when a component with the name of 'input' is requested
manywho.component.register('component_name', myComponent, ['input']);
```

### Component that displays multiple items

If you need to create a component to display multiple items of the same type e.g. table, list, radio, etc Then you should create an items component.
The UI framework includes a higher order component that handles selection, pagination & searching that you can register a custom component into.

Take a look at the [Table](https://github.com/manywho/ManyWho_HTML5_Players2/wiki/Table%20Component) component as an example, or the [Select](https://github.com/manywho/ManyWho_HTML5_Players2/wiki/Select%20Component) component for a more advanced example.

### Overriding a default component

The default containers / components can be overridden by registering your custom component with the same name as the default component. 
This is only currently supported in custom players, the call to `manywho.component.register` will need to go at the top of the `initialize` 
function in the player HTML.

### Loading Custom Components Resources

1. Upload your resources to a publicly available url (this url will need to support CORS).
1. Create a custom player using the Player tool in the Admin area.
1. Alter the `manywho` object by adding a "customResources" property as shown below.

```javascript
var manywho = {
    cdnUrl: 'https://assets.manywho.com',
    customResources: [
        "https://mydomain.com/js/test.js"
    ],
    initialize: function () {
        // Your usual initialize code here...
    }
}
```

Any custom resource file loaded using the customResources property will be included into the player after the manywho resources have finished loading. If you need your resources to load first then add them as script or link tags to the player directly.