Container that displays its children vertically in a column.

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

Flow: https://flow.manywho.com/c5a50df2-f24b-4342-9fbd-1c91747ac0cf/play/default/?flow-id=8fcab5aa-9466-480f-94cd-f2a651eef767

Package: [Download](https://s3.amazonaws.com/mw-documentation/flow-examples/vertical.json)