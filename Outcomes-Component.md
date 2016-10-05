Only displays any associated Outcomes, useful for more complex positioning Outcomes within a Page Layout. Outcomes will be rendered in a `row`
so they can be aligned using the bootstrap column classes.

## Attributes

```json
"attributes": {
  "justify": "warning",
  "group": "vertical",
  "outcomeClasses": "col-xs-12",
  "classes": "myclass"
}
```

Key | Value | Description
--- | ----- | -----------
justify | string | left, center, right
group | string | The bootstrap button groupings: horizontal or vertical
outcomeClasses | string | Custom class names that will be added to each child Outcome
classes | string | Part of our classes framework (see the Customization section), added to the root element
