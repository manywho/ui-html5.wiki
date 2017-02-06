Displays a list of complex objects as series of individual Tiles. By default each tile is 300px by 300px, you can change this by overriding
the `mw-tiles-item-container` class.

## Content

The first defined column will be displayed as the heading of the tile, the second defined column is displayed as a paragraph in the "body" 
of each tile. Every other column will be displayed at the bottom of the tile using a "**Label**: Content" format.

## Outcomes

Outcomes associated with the tiles component will be displayed at the bottom of each tile. Each outcome's width is distributed evenly i.e.
one outcome would fill the entire width, two outcomes would be 50% wide each, etc

If any outcome is found with a type of `Delete` it will displayed in the top right corner of the tile.

### Is Bulk Action

If an outcome is defined as `Is Bulk Action` it will be displayed above the tiles and will operate on whatever item(s) are selected.

## Search

A search box can be made visible by checking the `Searchable` option in the table component editor. If the tiles are populated from a list
the search will act upon every visible column, if the tiles gets its items from a service the search will be handled by the service.

## Pagination

By default pagination is disabled for tiles populated by a list. You can enable it by setting the `pagination` attribute to `true`.

You can adjust the amount of items that are displayed per page (default is 20) by changing the `paging.tiles` setting. See [Settings](Settings) 
for more information. Alternatively you can adjust the page size for a specific tiles component by adding the `paginationSize` attribute.

## Attributes

```json
"attributes": {
  "classes": "myclass1 myclass2",
  "pagination": false,
  "paginationSize": 10,
  "noResults": null
}
```

Key | Value | Description
--- | ----- | -----------
classes | strings | Custom class names that will be added to the `mw-tiles` element
pagination | true or false | Enable pagination if the table is bound to a list of items
paginationSize | number | Set the number of items displayed on each "page" of this table. Set to zero to display all items (if supported by the Service the table is loading data from)
noResults | string | Custom messsage that will be displayed if no results are found

### Examples

Flow: https://flow.manywho.com/c5a50df2-f24b-4342-9fbd-1c91747ac0cf/play/default/?flow-id=452c712b-4fa9-40d7-accf-6b349b771653

Package: [Download](https://s3.amazonaws.com/mw-documentation/flow-examples/tiles.json)