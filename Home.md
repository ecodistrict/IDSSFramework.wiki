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

### Note on id strings

In almost every message, there is one or more identity strings (`id`, `moduleId`, etc). These should in all cases be (valid CSS2 identifiers)[http://www.w3.org/TR/CSS21/grammar.html#scanner] AND (valid HTML4 identifiers)[http://www.w3.org/TR/CSS21/grammar.html#scanner], because they are used in the dashboard web application to form CSS class names, HTML tag attributes, etc.

In conclusion, id strings should start with a lowercase letter `[a-z]` and may be followed by any number of letters, digits `[0-9]`, hyphens `-` and  underscores `_`. In other words, they should match the regex `[a-z][a-z0-9-_]*`.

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
  "id": "FooBar-CheeseModel-v1.0",
  "name": "Cheese Model",
  "description": "A model to assess cheese quality.",
  "kpiList": [
    "cheese-taste-kpi",
    "cheese-density-kpi"
  ]
}
```

Some notes:
* `id` is the identity of the module in the IDSS Framework. It should be unique.
* `name` and `description` are shown to end users.
* `kpiList` is a list of aliases (ids) for the KPIs the module can compute.

### `selectModel` request
Sent by the dashboard when the end user picks a model to compute a KPI.

### `selectModel` response
Sent by a module to inform the dashboard what inputs are needed to compute the KPI.

```json
{
  "method": "selectModel",
  "type": "response",
  "moduleId": "FooBar-CheeseModel-v1.0",
  "kpiAlias": "cheese-price-kpi",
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
      ],
      "type": "select",
      "value": "edammer"
    }
  ]
}
```