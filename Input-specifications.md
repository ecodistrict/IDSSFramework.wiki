Each module defines an input specification for each KPI it delivers. It is returned in the `selectModel` response to inform the dashboard what input the module is requesting to compute a KPI.

An input specification is a JSON array containing zero or more inputs as defined below. See the [conversation example](Basic-conversation-example#selectmodel-response) for a simple example.

## Atomic inputs

Atomic inputs are "atomic" in the sense that they do not contain other inputs. They typically correspond directly to the values we are requesting: Numbers, strings, boolean values, etc. They are written as JSON objects with required properties `type`, `key` and `label`, and often a few other required or optional properties.

### Number input
| Name | Allowed value(s) | Required | Notes |
| ---- | ---------------- | -------- | ----- |
| `type` | `"number"` | **yes** |
| `key` | [key string](Messaging-reference#valid-identity-and-key-strings) | **yes** | Key string used to identify the input |
| `label` | string | **yes** |
| `min` | number, `null` | no | Minimal allowed value number. Omit or set to `null` if no limit is desired. |

