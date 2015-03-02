Each module defines an input specification for each KPI it delivers. It is returned in the `selectModel` response to inform the dashboard what input the module is requesting to compute a KPI.

An input specification is a JSON array containing zero or more inputs as defined below. See the [conversation example](Basic-conversation-example#selectmodel-response) for a simple example.

### JSON literals

Just a note: When we write number, string, and boolean below, we mean the JSON literals.
* Valid numbers are for example `0`, `1000`, `-3.14 and `.5`.
* Valid boolean literals are `True` and `False`.
* Valid strings are for example `"aoeu"` and `"10\u00b2 \u00b5m"` ("10² µm").

See the [JSON specification](http://json.org/) for more details.

### Optional parameters

Many inputs have optional parameters. If you don't want to specify some of them, just omit them, or set their value to `null`.

## Atomic inputs

Atomic inputs are "atomic" in the sense that they do not contain other inputs. They typically correspond directly to the values we are requesting: Numbers, strings, boolean values, etc. They are written as JSON objects with required properties `type`, `key` and `label`, and often a few other required or optional properties.

### Number input
| Name | Allowed value(s) | Required | Notes |
| ---- | ---------------- | :------: | ----- |
| `type` | `"number"` | **yes** |
| `key` | [key string](Messaging-reference#valid-identity-and-key-strings) | **yes** | Key string used to identify the input |
| `label` | [string](#json-literals) | **yes** |
| `value` | [number](#json-literals), `null` | no | Default value. |
| `unit` | [string](#json-literals), `null` | no | Unit of measurement. |
| `min` | [number](#json-literals), `null` | no | Minimal allowed value. Default: no limit. |
| `max` | [number](#json-literals), `null` | no | Maximal allowed value. Default: no limit. |

### Text input
| Name | Allowed value(s) | Required | Notes |
| ---- | ---------------- | :------: | ----- |
| `type` | `"text"` | **yes** |
| `key` | [key string](Messaging-reference#valid-identity-and-key-strings) | **yes** | Key string used to identify the input |
| `label` | [string](#json-literals) | **yes** |
| `value` | [string](#json-literals), `null` | no | Default value. |


### Select input
Renders as a drop-down list (HTML `<select>` tag). The value sent back to the module will be the `key` string of the selected option.

| Name | Allowed value(s) | Required | Notes |
| ---- | ---------------- | :------: | ----- |
| `type` | `"select"` | **yes** |
| `key` | [key string](Messaging-reference#valid-identity-and-key-strings) | **yes** | Key string used to identify the input |
| `label` | [string](#json-literals) | **yes** |
| `options` | list of objects with required properties `key` and `label`, both strings | **yes** | `key` should be a string and unique to the input
| `value` | [string](#json-literals), `null` | no | If not null, must be a string equal to the `key` of one of the options. See example below. |

Example:
```json
{
  "key": "cheese-type",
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
| `key` | [key string](Messaging-reference#valid-identity-and-key-strings) | **yes** | Key string used to identify the input |
| `label` | [string](#json-literals) | **yes** |
| `value` | [boolean](#json-literals), `null` | no | Checked? Default: `False`.|

## Non-atomic inputs

The non-atomic input types may contain other inputs.

### Input group
An ordered, labeled list of inputs. This is typically used to structure the inputs more clearly.

| Name | Allowed value(s) | Required | Notes |
| ---- | ---------------- | :------: | ----- |
| `type` | `"inputGroup"` | **yes** |
| `key` | [key string](Messaging-reference#valid-identity-and-key-strings) | **yes** | Key string used to identify the input |
| `label` | [string](#json-literals) | **yes** | Rendered as a headline for all the inputs in the group.
| `inputs` | list of inputs, atomic or non-atomic | **yes** |

Example:
```json
{
  "key": "important-questions",
  "type": "inputGroup",
  "label": "Two important questions",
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
```

Example of returned data (if this were the only input in the input specification)
```json
{
  "important-questions": {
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
  "key": "list-of-people",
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
```

Example of returned data (if this were the only input in the input specification):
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