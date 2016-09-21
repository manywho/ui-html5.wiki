The UI framework supports validating components before sending the metadata to ManyWho for more complex validation. This can be useful 
for reducing latency on mobile devices, constrained bandwidth clients, or if you want to implement custom validation e.g. an input 
that accepts a certain format.

Client side validation is disabled by default, you can enable it by changing the `validation.isEnabled` [Setting](Settings) to true.

### Outcomes

Client side validation will only be performed by the Flow is progressed forward via an Outcome that has been configured as a "Save Changed Values".

### Default Validation Rules

Currently the client side validation rules will only check if required components have a selected value, for a component to be considered
invalid it will need to satisfy the following rules:

* `isRequired` is set to `true`
* `contentValue` is null or an empty string
* `objectData` is null or an empty array

### Custom Validation

You can override the default validation rules in a custom component by calling:

`manywho.state.setComponent('<component Id>', { isValid: false, validationMessage: 'custom message' }, this.props.flowKey)`

Or to set a component as valid:

`manywho.state.setComponent('<component Id>', { isValid: true }, this.props.flowKey)`