Container that combines mulitple child chart components into a single chart.

For example, you have 2 Lists of the same Type that you want to compare using a single chart visualization:

- Create a Chart container
- Add 2 charts, one bound to the first List and the other bound to the other List

The result will be rendered as a single chart with 2 datasets e.g. a Line chart with 2 lines.

There are a few of gotchas to be aware of when using the Chart container:

- The chart type will be defined by the first chart in the container i.e. if the container has a bar & line chart as children the rendered
result will be a bar chart
- The label columns in both charts will need to be the same
- If any of the data for any of the charts is loaded async via an ObjectDataRequest they will all have to finish loading before the chart is displayed 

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