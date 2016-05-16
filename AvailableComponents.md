# Available Components

| Name | Description | Notes | Attributes |
| ---- | ----------- | ----- | ---------- |
| Content | Richtext WYWIWYG editor | | |
| File Upload | Allows the user to upload files | | **isAutoUpload**: true to upload immediately after selecting file(s) |
| Flip | Container that displays 2 children and animates between them | Supports only 2 child items. Default width and height are 250px, you can override this by adding a custom style: .mw-flip.flip-container, .mw-flip.front, .mw-flip.back | |
| Group | Container that displays it's children in a set of tabs | | |
| Hidden | Does not display anything | Useful for when you need a value to exist on a page for validation | |
| Horizontal | Container that displays its children horizontally | Based on a 12 column grid, children are divided equally | |
| IFrame | Embedded browser window | Web content is loaded from the imageUri metadata property |
| Image | Displays an image | Image is displayed via the imageUri metadata property |
| Inline | Container that displays its children horizontally inline | Children are displayed side by side and will wrap |
| Input | Accept input from a user | Supports: text, boolean, date, password, number | **dateTimeFormat**: format string for displaying datetimes |
| List | Bullet or numbered list | | **ordered**: true to display as a numbered list |
| Presentation | Displays rich text content | | |
| Radio | Mutually exclusive list picker | | **multiselect**: true to display a list of checkboxes |
| Select | Displays a combobox | | |
| Table | | | **borderless**: true to remove the table-bordered style </br> **striped**: true to add the table-striped style </br> **radio**: true to display radio button selection in a prepended column </br> **pagination**: true to enable pagination on a table bound to a list </br> **classes**: string of class names that will be added to the table-container element </br> **outcomes**: icons to display outcomes as icons only |
| Textarea | Multiline text input | | |
| Vertical | Container that displays its children vertically | | |