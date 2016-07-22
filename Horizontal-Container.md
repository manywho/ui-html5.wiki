Container that displays its children horizontally, based on the bootstrap 12 column grid: https://getbootstrap.com/css/#grid

Child items of this container will be divided into the 12 column grid equally e.g. horizontal container with 3 child items; each child item would occupy 4 columns.

## Attributes

```json
"attributes": {
  "isCollapsible": false,
  "isCollapsed": false,
  "collapseGroup": "my group",
}
```

Key | Value | Description
--- | ----- | -----------
isCollapsible | true or false | Set to true to enable collapse / expand toggle behavior, overrides the global setting.
isCollapsed | true or false | Set to true to display the container initially collapsed, overrides the global setting.
collapseGroup | string | Name of the group this container belongs too, all containers in the same group share collapse / expanded state.

### Examples

Flow: https://flow.manywho.com/c5a50df2-f24b-4342-9fbd-1c91747ac0cf/play/default/?flow-id=2d6cfd82-4148-40a4-a170-9c5d5c204883

Package: [Download](https://s3.amazonaws.com/mw-documentation/flow-examples/horizontal.json)