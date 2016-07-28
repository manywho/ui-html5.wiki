Container that displays its children horizontally side by side and will wrap if there isn't enough horizontal space available.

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

Flow: https://flow.manywho.com/c5a50df2-f24b-4342-9fbd-1c91747ac0cf/play/default/?flow-id=25f6ceca-d402-432a-ae95-e4824f84fdd3

Package: [Download](https://s3.amazonaws.com/mw-documentation/flow-examples/inline.json)