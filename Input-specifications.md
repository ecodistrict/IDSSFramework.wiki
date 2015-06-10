Each module defines an input specification for each KPI it delivers. It is returned in the `selectModule` response to inform the dashboard what input the module is requesting to compute a KPI.

An input specification is a JSON array containing zero or more inputs as defined below. See the [conversation example](Basic-conversation-example#selectmodule-response) for a simple example.

## How to format the specification

An input specification is a JSON object with key-value pairs. The keys identify inputs and the corresponding values define what sort of input it is.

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

An example of input data to expect in return would then be something like
```json
{
  "name": "Sally",
  "shoe-size": 42
}
```

### Valid keys

There is one important rule about the keys: They must be [web-friendly strings](Messaging-reference#web-friendly-strings).

**Keys in nested inputs:** Non-atomic inputs like [`inputGroup`](#input-group) and [`list`](#input-list) contain other inputs. In such cases, it is perfectly fine to use a key several times in the input specification, just as long as each key is unique to the object it sits in. Maybe it's easiest to understand through an example:

```json
{
  "name": {
    "type": "text",
    "label": "Parent name"
  },
  "age": {
    "type": "number",
    "label": "Parent age"
  },
  "children": {
    "type": "list",
    "label": "Children",
    "inputs": {
      "name": {
        "type": "text",
        "label": "Child name"
      },
      "age": {
        "type": "number",
        "label": "Child age"
      }
    }
  }
}
```

An example of data that could be returned:
```json
{
  "name": "Tatsuo",
  "age": 35,
  "children": [
    {
      "name": "Satsuki",
      "age": 11
    },
    {
      "name": "Mei",
      "age": 4
    }
  ]
}
```

### JSON literals

Just a note: When we write number, string, and boolean below, we mean the JSON literals.
* Valid numbers are for example `0`, `1000`, `-3.14` and `.5`.
* Valid boolean literals are `true` and `false`.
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
  "shoe-brand": { "type": "text", "label": "Shoe brand" },
}
```


## Atomic inputs

Atomic inputs are "atomic" in the sense that they do not contain other inputs. They typically correspond directly to the values we are requesting: Numbers, strings, boolean values, etc. They are written as JSON objects with required properties `type` and `label`, and often a few other required or optional properties.

### Number input
| Name | Allowed value(s) | Required | Notes |
| ---- | ---------------- | :------: | ----- |
| type | `"number"` | **yes** |
| label | [string](#json-literals) | **yes** |
| order | [number](#json-literals) or `null` | no | Read about [input order](#input-order) |
| value | [number](#json-literals) or `null` | no | Default value. |
| unit | [string](#json-literals) or `null` | no | Unit of measurement. |
| min | [number](#json-literals) or `null` | no | Minimal allowed value. Default: no limit. |
| max | [number](#json-literals) or `null` | no | Maximal allowed value. Default: no limit. |

### Text input
| Name | Allowed value(s) | Required | Notes |
| ---- | ---------------- | :------: | ----- |
| type | `"text"` | **yes** |
| label | [string](#json-literals) | **yes** |
| order | [number](#json-literals) or `null` | no | Read about [input order](#input-order) |
| value | [string](#json-literals), `null` | no | Default value. |


### Select input
Renders as a drop-down list (HTML `<select>` tag).

**Note**: The definition is rather similar to the HTML element, so the documentation of [`<select>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/select) and [`<option>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/option) at MDN may be helpful.

The value sent back to the module will bethe `value` string of the selected option, if any 

| Name | Allowed value(s) | Required | Notes |
| ---- | ---------------- | :------: | ----- |
| type | `"select"` | **yes** |
| label | [string](#json-literals) | **yes** |
| options | list of objects with required properties `value` and `label`, both strings | **yes** |
| order | [number](#json-literals) or `null` | no | Read about [input order](#input-order) |
| value | [string](#json-literals), `null` | no | If not null, must be a string equal to the `value` of one of the options. See example below. |

Example:
```json
{
  "cheese-type": {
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
}
```

### Checkbox input
| Name | Allowed value(s) | Required | Notes |
| ---- | ---------------- | :------: | ----- |
| type | `"checkbox"` | **yes** |
| label | [string](#json-literals) | **yes** |
| order | [number](#json-literals) or `null` | no | Read about [input order](#input-order) |
| value | [boolean](#json-literals), `null` | no | Checked? Default: `False`.|

## Non-atomic inputs

The non-atomic input types may contain other inputs.

### Input group
An ordered, labeled list of inputs. This is typically used to structure the inputs more clearly.

| Name | Allowed value(s) | Required | Notes |
| ---- | ---------------- | :------: | ----- |
| type | `"inputGroup"` | **yes** |
| label | [string](#json-literals) | **yes** | Rendered as a headline for all the inputs in the group.
| order | [number](#json-literals) or `null` | no | Read about [input order](#input-order) |
| inputs | object with key-input pairs (inputs may be atomic or non-atomic) | **yes** |

Example:
```json
{
 "personal-data": {
    "type": "inputGroup",
    "label": "Personal data",
    "inputs": {
      "name": {
        "type": "text",
        "label": "Your name"
      },
      "shoe-size": {
        "value": 42,
        "type": "number",
        "label": "Your shoe size"
      }
    }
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
**Note: The input list has been deprecated and is disabled in current version of dashboard. If you think its useful feel free to submit a feature request. The preferred option to handle several input objects, for example individual buildings, is to use the `geojson` input where all geometric features become an object in the collection.**

The input list is used when you want to allow an arbitrary number of identically structured inputs, for example letting the end user specify a list of similar objects. The list is empty at the outset, and the end user can then add items to the list.

The value returned for this input is a list of objects, each one with the key-value pairs defined in the `inputs` property.

| Name | Allowed value(s) | Required | Notes |
| ---- | ---------------- | :------: | ----- |
| type | `"list"` | **yes** |
| label | [string](#json-literals) | **yes** | Rendered as a headline for all the inputs in the group.
| order | [number](#json-literals) or `null` | no | Read about [input order](#input-order) |
| inputs | object with key-input pairs (inputs may be atomic or non-atomic) | **yes** |

Example:

```json
{
  "list-of-people": {
    "type": "list",
    "label": "Add people and their shoe sizes",
    "inputs": {
      "name": {
        "type": "text",
        "label": "Name"
      },
      "shoe-size": {
        "type": "number",
        "label": "Shoe size",
        "value": 42
      }
    }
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

### Geojson
The geojson input is the preferred way to handle several similar objects in the same request, for example buildings or any other object representable by points, lines or polygons. The geojson input displays a map with an upload file functionality and gives the user a way to preview the geojson data and edit the properties of the features on the map.

The returned value is the geojson data nested in the `startModule` message.

| Name | Allowed value(s) | Required | Notes |
| ---- | ---------------- | :------: | ----- |
| type | `"geojson"` | **yes** |
| label | [string](#json-literals) | **yes** | Rendered as a headline for all the inputs in the group.
| order | [number](#json-literals) or `null` | no | Read about [input order](#input-order) |
| inputs | object with key-input pairs (inputs may be atomic or non-atomic) | **yes** |

Example:

```json
"buildings": {
  "type": "geojson",
  "geometryObject": "polygon",
  "label": "Define buildings with GeoJSON polygon geometries",
  "inputs": {
    "num-storeys": {
      "type": "number",
      "label": "Number of storeys",
      "min": 1,
      "max": 10,
      "value": 3
    },
    "glazing": {
        "type": "number",
        "label": "Glazing area",
        "unit": "%",
        "min": 1,
        "max": 100,
        "value": 40
    }, 
    "year-of-construction": {
        "type": "number",
        "label": "Year of construction",
        "min": 1400,
        "max": 2100,
        "value": 1930
    }, 
    "usage": {
        "type": "select",
        "options": [{
          "value": "detached",
          "label": "Detached house"
        }, {
          "value": "block-of-flats",
          "label": "Block of flats"
        }, {
          "value": "office",
          "label": "Office"
        }],
        "label": "Usage",
        "value": "block-of-flats"
    }, 
    "building-type": {
        "type": "select",
        "options": [{
          "value": "concrete",
          "label": "Concrete"
        }, {
          "value": "wood",
          "label": "Wooden"
        }, {
          "value": "brick",
          "label": "Brick"
        }],
        "label": "Building type",
        "value": "wood"
    }
  }
}
```

Example of returned data:
```json
{
  "buildings": {
     "type": "geojson",
     "value": "geojson data"
   }
}
```