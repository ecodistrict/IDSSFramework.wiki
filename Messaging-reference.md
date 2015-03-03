This is a really dry summary of the messages we send. You may also want to read a [[Basic conversation example]].

### Web-friendly strings

In almost every message, there are strings used as identifier (usually named `moduleId`, `kpiId`, etc). These should in all cases be [valid CSS2 identifiers](http://www.w3.org/TR/CSS21/grammar.html#scanner) AND [valid HTML4 identifiers](http://www.w3.org/TR/html4/types.html#type-id), because they are used in the dashboard web application to form CSS class names, HTML tag attributes, etc.

The same rule holds for the keys used in [[Input specifications]].

In conclusion, id and key strings should start with a lowercase letter `[a-z]` and may be followed by any number of letters, digits `[0-9]`, hyphens `-` and  underscores `_`. In other words, they should match the regex `^[a-z][a-z0-9-_]*$`.

* **Do**: `foo`, `foo-bar-123`, `baz__33`, `a1`.
* **Don't**: `FooBar`, `foo bar`, `_baz`, `1a`.


### JSON literals

When we write number, string, and boolean below, we mean the JSON literals.
* Valid numbers are for example `0`, `1000`, `-3.14` and `.5`.
* Valid boolean literals are `True` and `False`.
* Valid strings are for example `"aoeu"` and `"10\u00b2 \u00b5m"` ("10² µm").

See the [JSON specification](http://json.org/) for more details.

## Messages

### `getModels` request

**Sent by dashboard on `models` event.**

JSON object with the following properties:

| Name | Allowed value(s) | Required | Notes |
| ---- | ---------------- | :------: | ----- |
| `method` | `"getModels"` | **yes** |
| `type` | `"request"` | **yes** |

### `getModels` response

**Sent by module on `dashboard` event.**

JSON object with the following properties:

| Name | Allowed value(s) | Required | Notes |
| ---- | ---------------- | :------: | ----- |
| `method` | `"getModels"` | **yes** |
| `type` | `"response"` | **yes** |
| `moduleId` | [web-friendly string](#web-friendly-strings) | **yes** | Should be unique as it identifies the module. |
| `name` | [string](#json-literals) | **yes** | Name of the module.
| `description` | [string](#json-literals) | **yes** | Description of the module.
| `kpiList` | array of KPI ids (must be [web-friendly strings](#web-friendly-strings)) | **yes** |

### `selectModel` request

**Sent by dashboard on `models` event.**

JSON object with the following properties:

| Name | Allowed value(s) | Required | Notes |
| ---- | ---------------- | :------: | ----- |
| `method` | `"selectModel"` | **yes** |
| `type` | `"request"` | **yes** |
| `moduleId` | [web-friendly string](#web-friendly-strings) | **yes** |
| `variantId` | [string](#json-literals) | **yes** | Used by dashboard for tracking.
| `kpiId` | [web-friendly string](#web-friendly-strings) | **yes** |


### `selectModel` response

**Sent by module on `dashboard` event.**

JSON object with the following properties:

| Name | Allowed value(s) | Required | Notes |
| ---- | ---------------- | :------: | ----- |
| `method` | `"selectModel"` | **yes** |
| `type` | `"response"` | **yes** |
| `moduleId` | [web-friendly string](#web-friendly-strings) | **yes** |
| `variantId` | [string](#json-literals) | **yes** | Used by dashboard for tracking. Return the same value received in the [`selectModel` request](#selectmodel-request).
| `kpiId` | [web-friendly string](#web-friendly-strings) | **yes** |
| `inputSpecification` | [input specification JSON object](Input-specifications) | **yes** |

### `startModel` request

**Sent by dashboard on `models` event.**

JSON object with the following properties:

| Name | Allowed value(s) | Required | Notes |
| ---- | ---------------- | :------: | ----- |
| `method` | `"startModel"` | **yes** |
| `type` | `"request"` | **yes** |
| `moduleId` | [web-friendly string](#web-friendly-strings) | **yes** |
| `variantId` | [string](#json-literals) | **yes** | Used by dashboard for tracking.
| `kpiId` | [web-friendly string](#web-friendly-strings) | **yes** |
| `inputData` | JSON object with input data | **yes** | Corresponding to the `inputSpecification` previously received from the module. See [[Input specifications]] and [[Basic conversation example]]. |

### `startModel` response

**Sent by module on `dashboard` event.**

JSON object with the following properties:

| Name | Allowed value(s) | Required | Notes |
| ---- | ---------------- | :------: | ----- |
| `method` | `"startModel"` | **yes** |
| `type` | `"response"` | **yes** |
| `moduleId` | [web-friendly string](#web-friendly-strings) | **yes** |
| `variantId` | [string](#json-literals) | **yes** | Used by dashboard for tracking. Return the same value received in the [`startModel` request](#selectmodel-request).
| `kpiId` | [web-friendly string](#web-friendly-strings) | **yes** |
| `status` | `"processing"` or `"success"` | **yes** |

### `modelResult` message

**Sent by module on `dashboard` event.**

JSON object with the following properties:

| Name | Allowed value(s) | Required | Notes |
| ---- | ---------------- | :------: | ----- |
| `method` | `"startModel"` | **yes** |
| `type` | `"result"` | **yes** |
| `moduleId` | [web-friendly string](#web-friendly-strings) | **yes** |
| `variantId` | [string](#json-literals) | **yes** | Used by dashboard for tracking. Return the same value received in the [`startModel` request](#selectmodel-request).
| `kpiId` | [web-friendly string](#web-friendly-strings) | **yes** |
| `outputs` | JSON array with JSON objects | **yes** | See [[Basic conversation example]].