Accept input from a user, supports: text, boolean, date, password & number.

## Validation & Masking

When an Input is bound to a String value additional masking and validation can be implemented to support more advanced input scenarios. The `validation` attribute will accept a regular expression
which will be used to check if the inputted value is valid. The `validationMessage` attribute can be used to display a custom message if the inputted value is considered invalid according to the
regular expression.

Clientside validation will need to enabled for the `validation` & `validationMessage` attributes to take effect. More information on clientside validation can be found [here](https://github.com/manywho/ManyWho_HTML5_Players2/wiki/Client%20Side%20Validation)

You can add a mask to the Input by using the `mask` attribute, more details on the supported masking formats can be found here: https://github.com/insin/inputmask-core#pattern

## Attributes

```json
"attributes": {
  "dateTimeLocale": "en-us",
  "dateTimeFormat": "MM/DD/YYYY hh:mm:ss",
  "minimum": null,
  "maximum": null,
  "step": 1,
  "validation": null,
  "validationMessage": null,
  "mask": null,
  "autocomplete": null,
  "useCurrent": true
}
```

Key | Value | Description
--- | ----- | -----------
dateTimeLocale | {locale} | By default, the input field for DateTime Content Types, displayes using "en-us". Other locales are supported. For more information, please refer to the documentation here: [https://github.com/moment/moment/tree/develop/locale](https://github.com/moment/moment/tree/develop/locale)
dateTimeFormat  | {format} | By default the date picker (only enabled with DateTime Content Types) does not display the time or allow users to specify a time, when selecting a date the time component will default to 00:00:00. More information on accepted dateTimeFormat strings can be found here: [http://momentjs.com/docs/#/displaying/format](http://momentjs.com/docs/#/displaying/format)
minimum | Number | For number inputs, the minimum value that will be accepted
maximum | Number | For number inputs, the maximum value that will be accepted
step | Number | For number inputs, how much the number will increment / decrement by when the spinner arrows are clicked
validation | String | Regular expression to test inputted value against
validationMessage | String | Custom message to be displayed if validation regular expression fails
mask | String | Format that inputted value must conform to
autocomplete | String | Disable / enable autocomplete. Maps to the HTML5 autocomplete attribute
useCurrent | Boolean | Specific to datetime inputs: set to true to auto select the current date & time when the datetime picker is opened

### Examples

Flow: https://flow.manywho.com/c5a50df2-f24b-4342-9fbd-1c91747ac0cf/play/default/?flow-id=f5a1f08f-472b-4172-8d96-7e04a709e802

Package: [Download](https://s3.amazonaws.com/mw-documentation/flow-examples/input.json)