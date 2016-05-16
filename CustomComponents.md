# Custom Components

A UI component consists of at least one [React](https://facebook.github.io/react/) component and potentially some optional CSS.

### Basic Container

```javascript
var myContainer = React.createClass({
 
    render: function () {
 
        // Get the basic info about this container e.g. id, name, etc
        var model = manywho.model.getContainer(this.props.id, this.props.flowKey);
        
        // Get the classes that should be applied to this container e.g. mw-container-name
        var classes = manywho.styling.getClasses(this.props.parentId, this.props.id, 'container_name', this.props.flowKey);
        
        // Get any outcomes that have been bound to this container
        var outcomes = manywho.model.getOutcomes(this.props.id, this.props.flowKey);
        
        // Get any child containers & components that need to be displayed in this container
        var children = manywho.model.getChildren(this.props.id, this.props.flowKey);
 
        // Get the React components for each child model item of this container
        var components = manywho.component.getChildComponents(children, this.props.id, this.props.flowKey)  
 
        // Get the React components for each outcome
        var outcomeComponents = outcomes && outcomes.map(function (outcome) {
            return React.createElement(manywho.component.getByName('outcome'), { id: outcome.id, flowKey: this.props.flowKey });
        }, this);
 
        return React.DOM.div({ className: classes.join(' '), id: this.props.id }, [
            React.DOM.p(null, 'My Container!'),
            components,
            outcomeComponents
        ]);
 
    }
 
});

// (Required) Register this container with the framework so it can be found later in the rendering cycle
manywho.component.register('container_name', myContainer);
 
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

### Overriding a default component

The default containers / components can be overridden by registering your custom component with the same name as the default component. 
This is only currently supported in custom players, the call to `manywho.component.register` will need to go at the top of the `initialize` 
function in the player HTML.

```
You will need to add your custom components js and css (if required) to a custom player for the component to be visible. 
You can find more information on this here: Loading Custom Resources
```