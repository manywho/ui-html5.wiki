Accept input from a user, supports: text, boolean, date, password & number.

## Attributes

```json
"attributes": {
  "dateTimeLocale": "en-us",
  "dateTimeFormat": "MM/DD/YYYY hh:mm:ss",
  "minimum": null,
  "maximum": null,
  "step": 1
}
```

Key | Value | Description
--- | ----- | -----------
dateTimeLocale | {locale} | By default, the input field for DateTime Content Types, displayes using "en-us". Other locales are supported. For more information, please refer to the documentation here: [https://github.com/moment/moment/tree/develop/locale](https://github.com/moment/moment/tree/develop/locale)
dateTimeFormat  | {format} | By default the date picker (only enabled with DateTime Content Types) does not display the time or allow users to specify a time, when selecting a date the time component will default to "now". More information on accepted dateTimeFormat strings can be found here: [http://momentjs.com/docs/#/displaying/format](http://momentjs.com/docs/#/displaying/format)
minimum | Number | For number inputs, the minimum value that will be accepted
maximum | Number | For number inputs, the maximum value that will be accepted
step | Number | For number inputs, how much the number will increment / decrement by when the spinner arrows are clicked

### Examples

Flow: https://flow.manywho.com/c5a50df2-f24b-4342-9fbd-1c91747ac0cf/play/default/?flow-id=f5a1f08f-472b-4172-8d96-7e04a709e802

Package: [Download](https://s3.amazonaws.com/mw-documentation/flow-examples/input.json)