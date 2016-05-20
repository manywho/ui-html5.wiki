Displays a combobox that allows a user to select one or more items. This component wraps the excellent [react-select](https://github.com/JedWatson/react-select).

If the Select's items are fetched from a service (via an ObjectDataRequest) a refresh button if appended to the right of the combobox
that will fire the ObjectDataRequest again when clicked.

By default the maximum number of items that will be fetched in an ObjectDataRequest for a Select component is 250. You can adjust the 
amount of items that are fetched by changing the `paging.select` setting. See [Settings](Settings] for more information.