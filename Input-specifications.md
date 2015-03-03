Each module defines an input specification for each KPI it delivers. It is returned in the `selectModel` response to inform the dashboard what input the module is requesting to compute a KPI.

An input specification is a JSON array containing zero or more inputs as defined below. See the [conversation example](Basic-conversation-example#selectmodel-response) for a simple example.

## How to format the specification

An input specification is a JSON object with key-value pairs. The keys identify inputs and the corresponding values define what sort of input it is.

There is one important rule about the keys: They must be [web-friendly strings](Messaging-reference#web-friendly-strings).

For example, a module can define an input specification like this:
```json
{
  "name": {
    "type": "text",
    "label": "Name"
  },
  "shoe-size": {
    "type": "number",
    "label": "Shoe size"
  }
}
```

An example of input data to expect would then be something like
```json
{
  "name": "Sally",
  "shoe-size": 42
}
```

### JSON literals

Just a note: When we write number, string, and boolean below, we mean the JSON literals.
* Valid numbers are for example `0`, `1000`, `-3.14` and `.5`.
* Valid boolean literals are `True` and `False`.
* Valid strings are for example `"aoeu"` and `"10\u00b2 \u00b5m"` ("10² µm").

See the [JSON specification](http://json.org/) for more details.

### Optional parameters

Many inputs have optional parameters. If you don't want to specify some of them, just omit them, or set their value to `null`. Setting optional parameters to `null` is always treated like leaving them out.

### Input order

The input specification typically contains more than one input, and so can non-atomic inputs like [`inputGroup`](#input-group). The key-value pairs in a JSON object are not ordered, so if you want the inputs to render in a certain order, just add an `order` attribute to the input. The `order` can be a number or `null`, or simply left out. The inputs are then rendered in ascending order, where `null` or a missing order number is treated as `"order": 0`.

So let's say you have a few inputs and you don't care about their order, except that one should always be first (last), then set it to a negative (positive) value:
```json
{
  "name": { "type": "text", "label": "Name", "order": -1 },
  "shoe-size": { "type": "number", "label": "Shoe size" },
  "shoe-brand": { "type": "text", "label": "Brand" },
}
```


## Atomic inputs

Atomic inputs are "atomic" in the sense that they do not contain other inputs. They typically correspond directly to the values we are requesting: Numbers, strings, boolean values, etc. They are written as JSON objects with required properties `type` and `label`, and often a few other required or optional properties.

### Number input
| Name | Allowed value(s) | Required | Notes |
| ---- | ---------------- | :------: | ----- |
| `type` | `"number"` | **yes** |
| `label` | [string](#json-literals) | **yes** |
| `order` | [number]json-literals) or `null` | no | [[Input order]] |
| `value` | [number](#json-literals) or `null` | no | Default value. |
| `unit` | [string](#json-literals) or `null` | no | Unit of measurement. |
| `min` | [number](#json-literals) or `null` | no | Minimal allowed value. Default: no limit. |
| `max` | [number](#json-literals) or `null` | no | Maximal allowed value. Default: no limit. |

### Text input
| Name | Allowed value(s) | Required | Notes |
| ---- | ---------------- | :------: | ----- |
| `type` | `"text"` | **yes** |
| `label` | [string](#json-literals) | **yes** |
| `order` | [number]json-literals) or `null` | no | [[Input order]] |
| `value` | [string](#json-literals), `null` | no | Default value. |


### Select input
Renders as a drop-down list (HTML `<select>` tag). The value sent back to the module will be the `key` string of the selected option.

| Name | Allowed value(s) | Required | Notes |
| ---- | ---------------- | :------: | ----- |
| `type` | `"select"` | **yes** |
| `label` | [string](#json-literals) | **yes** |
| `order` | [number]json-literals) or `null` | no | [[Input order]] |
| `options` | list of objects with required properties `key` and `label`, both strings | **yes** | `key` should be a string and unique to the input
| `value` | [string](#json-literals), `null` | no | If not null, must be a string equal to the `key` of one of the options. See example below. |

Example:
```json
{
  "label": "Cheese type",
  "type": "select",
  "value": "brie-cheese",
  "options": [
    {
      "value": "alp-cheese",
      "label": "Alpk\u00e4se"
    },
    {
      "value": "edam-cheese",
      "label": "Edammer"
    },
    {
      "value": "brie-cheese",
      "label": "Brie"
    }
  ]
}
```

### Checkbox input
| Name | Allowed value(s) | Required | Notes |
| ---- | ---------------- | :------: | ----- |
| `type` | `"checkbox"` | **yes** |
| `label` | [string](#json-literals) | **yes** |
| `order` | [number]json-literals) or `null` | no | [[Input order]] |
| `value` | [boolean](#json-literals), `null` | no | Checked? Default: `False`.|

## Non-atomic inputs

The non-atomic input types may contain other inputs.

### Input group
An ordered, labeled list of inputs. This is typically used to structure the inputs more clearly.

| Name | Allowed value(s) | Required | Notes |
| ---- | ---------------- | :------: | ----- |
| `type` | `"inputGroup"` | **yes** |
| `label` | [string](#json-literals) | **yes** | Rendered as a headline for all the inputs in the group.
| `order` | [number]json-literals) or `null` | no | [[Input order]] |
| `inputs` | list of inputs, atomic or non-atomic | **yes** |

Example:
```json
{
 "personal-data": {
    "type": "inputGroup",
    "label": "Personal data",
    "inputs": [
      {
        "key": "name",
        "type": "text",
        "label": "Your name"
      },
      {
        "value": 42,
        "key": "shoe-size",
        "type": "number",
        "label": "Your shoe size"
      }
    ]
  }
}
```

Example of returned data:
```json
{
  "personal-data": {
    "name": "John",
    "shoe-size": 39
  }
}
```

### Input list
The input list is used when you want to allow an arbitrary number of identically structured inputs, for example letting the end user specify a list of similar objects. The list is empty at the outset, and the end user can then add items to the list.

The value returned for this input is a list of objects, each one with the key-value pairs defined in the `inputs` property.

| Name | Allowed value(s) | Required | Notes |
| ---- | ---------------- | :------: | ----- |
| `type` | `"list"` | **yes** |
| `key` | [key string](Messaging-reference#valid-identity-and-key-strings) | **yes** | Key string used to identify the input |
| `label` | [string](#json-literals) | **yes** | Rendered as a headline for all the inputs in the group.
| `inputs` | list of inputs, atomic or non-atomic | **yes** |

Example:

```json
{
  "list-of-people": {
    "type": "list",
    "label": "Add people and their shoe sizes",
    "inputs": [
      {
        "key": "name",
        "type": "text",
        "label": "Name"
      },
      {
        "value": 42,
        "key": "shoe-size",
        "type": "number",
        "label": "Shoe size"
      }
    ]
  }
}
```

Example of returned data:
```json
{
  "list-of-people": [
    {
      "name": "John",
      "shoe-size": 39
    },
    {
      "name": "Sally",
      "shoe-size": 42
    }
  ]
}
```