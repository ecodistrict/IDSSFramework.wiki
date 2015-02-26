## Event names: `models` and `dashboard`
We have so far defined two events, `models` and `dashboard`.

* Models must subscribe to the `models` event. This is where the dashboard sends requests to models.
* Models send responses to the dashboard on the `dashboard` event, so the dashboard should of course subscribe to that.

Easy as pie!

## Messaging protocol
Here is a brief description of the messages sent between the dashboard and the modules.

All the following commands are IMB events of the kind `ekNormalEvent`. The payload is in each case a JSON string. (See http://json.org/). To be perfectly explicit, here is a simple example using the [Python IMB client](https://github.com/ecodistrict/pyimb/):

```python
models = imb_client.publish('models')
message = '{"type": "request", "method": "getModels"}'
payload = imb.encode_string(message)
models.signal_event(imb.ekNormalEvent, payload)
```

### Valid id strings

In almost every message, there is one or more identity strings (`id`, `moduleId`, `kpiId`, etc). These should in all cases be [valid CSS2 identifiers](http://www.w3.org/TR/CSS21/grammar.html#scanner) AND [valid HTML4 identifiers](http://www.w3.org/TR/html4/types.html#type-id), because they are used in the dashboard web application to form CSS class names, HTML tag attributes, etc.

In conclusion, id strings should start with a lowercase letter `[a-z]` and may be followed by any number of letters, digits `[0-9]`, hyphens `-` and  underscores `_`. In other words, they should match the regex `^[a-z0-9-_]*$`

* **Do**: `foo`, `foo-bar-123`, `baz__33`
* **Don't**: `FooBar`, `foo bar`, `_baz`, `123`.

### `getModels` request
The `getModels` request is sent by the dashboard to gather a list of connected modules. It looks like this:

```json
{
  "method": "getModels",
  "type": "request"
}
```

### `getModels` response
In response to the `getModels` request, all connected modules are expected to tell the dashboard about themselves. The response can look something like this:

```json
{
  "method": "getModels",
  "type": "response",
  "moduleId": "foo-bar_cheese-model-v1-0",
  "name": "Cheese Model",
  "description": "A model to assess cheese quality.",
  "kpiList": [
    "cheese-taste-kpi",
    "cheese-price-kpi"
  ]
}
```

Some notes:
* `id` is the identity of the module in the IDSS Framework. It must be unique and must be a [valid id string](#valid-id-strings).
* `name` and `description` are shown to end users.
* `kpiList` is a list of ids of KPIs the module can compute. It must be a list even if the module only computes one KPI. In other words, **do this**: `"kpiList": ["cheese-price-kpi"]` and **don't do** `"kpiList": "cheese-price-kpi"`.
* Another note on `kpiList`: The items in the list are ids, so they must be [valid id strings](#valid-id-strings).

### `selectModel` request
Sent by the dashboard when the end user picks a model to compute a KPI. First an example:

```json
{
  "type": "request",
  "method": "selectModel",
  "moduleId": "foo-bar_cheese-model-v1-0",
  "variantId": "503f191e8fcc19729de860ea",
  "kpiId": "cheese-price-kpi"
}
```

Notes:
* `moduleId` is the id previously stated as `id` in the `getModels` response. Only the module with that id is expected to respond.
* `inputs` is an [input specification](link), stating what inputs are needed to compute the KPI.
* `variantId` is a string used for identification in the dashboard. It must be returned in the response so the dashboard knows what do with it.

### `selectModel` response
Sent by a module to inform the dashboard what inputs are needed to compute the KPI.

Notes:
* `moduleId` indicates which module is selected. Only that model should respond to the request, of course.
* `inputs` is an [input specification](link), stating what inputs are needed to compute the KPI.
* `variantId` is the same string received in the `selectModel` request used for identification in the dashboard. It must be returned in the response so the dashboard knows what do with it.

Example:

```json
{
  "method": "selectModel",
  "type": "response",
  "moduleId": "foo-bar_cheese-model-v1-0",
  "kpiId": "cheese-price-kpi",
  "variantId": "503f191e8fcc19729de860ea",
  "inputs": [
    {
      "id": "mass",
      "label": "Weight",
      "min": 0,
      "type": "number",
      "unit": "kg"
    },
    {
      "id": "cheese-type",
      "label": "Cheese type",
      "type": "select",
      "value": "edammer",
      "options": [
        {
          "id": "alp-kase",
          "label": "Alpk\u00e4se"
        },
        {
          "id": "edammer",
          "label": "Edammer"
        },
        {
          "id": "brie",
          "label": "Brie"
        }
      ]
    }
  ]
}
```

### `startModel` request
Sent by the dashboard to ask a module to start calculating some KPI.

Example:
```json
{
  "type": "request",
  "method": "startModel",
  "moduleId": "foo-bar_cheese-model-v1-0",
  "variantId": "503f191e8fcc19729de860ea",
  "kpiId": "cheese-price-kpi",
  "inputs": 
}
```
        