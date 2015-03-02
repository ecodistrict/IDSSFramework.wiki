## Event names: `models` and `dashboard`
We have so far defined two events, `models` and `dashboard`.

* The dashboard sends things to models on the `models` event, so models must subscribe to it.
* Models sends things to the dashboard on the `dashboard` event, so the dashboard must subscribe to that.

Easy as pie!

## Messaging protocol
Here is a brief description of the messages sent between the dashboard and the modules.

### How to send messages through the IMB hub
By default, messages are sent as IMB events of the kind `ekNormalEvent`. The payload is in each case a JSON string. (See http://json.org/). To be perfectly explicit, here is a simple example using the [Python IMB client](https://github.com/ecodistrict/pyimb/):

```python
# python3 (strings are unicode objects!)
models = imb_client.publish('models')
message = '{"type": "request", "method": "getModels"}' 
payload = imb.encode_string(message) # Prepend string length and UTF-8 encode JSON string
models.signal_event(imb.ekNormalEvent, payload)
```

### Valid id strings

In almost every message, there is one or more identity strings (`moduleId`, `kpiId`, etc). These should in all cases be [valid CSS2 identifiers](http://www.w3.org/TR/CSS21/grammar.html#scanner) AND [valid HTML4 identifiers](http://www.w3.org/TR/html4/types.html#type-id), because they are used in the dashboard web application to form CSS class names, HTML tag attributes, etc.

In conclusion, id strings should start with a lowercase letter `[a-z]` and may be followed by any number of letters, digits `[0-9]`, hyphens `-` and  underscores `_`. In other words, they should match the regex `^[a-z][a-z0-9-_]*$`.

* **Do**: `foo`, `foo-bar-123`, `baz__33`.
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
* `moduleId` is the identity of the module in the IDSS Framework. It must be unique and must be a [valid id string](#valid-id-strings).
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
  "kpiId": "cheese-taste-kpi"
}
```

Notes:
* `kpiId` is the id of the KPI to compute (surprise). Note that it's in singular: One model may be selected to compute several different KPIs, but in any case the dashboard sends `selectModel` request for each KPI.
* `moduleId` is the id previously stated as `id` in the `getModels` response. Only the module with that id is expected to respond.
* `variantId` is a string used for identification in the dashboard. It must be returned in the response so the dashboard knows what do with it.

### `selectModel` response
Sent by a module to inform the dashboard what inputs are needed to compute the KPI.

Notes:
* `moduleId` indicates which module is selected. Only that model should respond to the request, of course.
* `inputSpecification` is an [input specification](link), stating what inputs are needed to compute the KPI.
* Note again that `kpiId` is in singular. A `selectModel` request/response is for one KPI only, and the module may of course return a different `inputSpecification` for each KPI it delivers.
* `variantId` is the same string received in the `selectModel` request used for identification in the dashboard. It must be returned in the response so the dashboard knows what do with it.

Example:

```json
{
  "method": "selectModel",
  "type": "response",
  "moduleId": "foo-bar_cheese-model-v1-0",
  "kpiId": "cheese-taste-kpi",
  "variantId": "503f191e8fcc19729de860ea",
  "inputSpecification": [
    {
      "key": "age",
      "label": "Age",
      "min": 0,
      "type": "number",
      "unit": "years"
    },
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
  ]
}
```

### `startModel` request
Sent by the dashboard to ask a module to start calculating some KPI.

Notes:
* The structure of the `inputData` variable is defined by the `inputSpecification`. See the [`selectModel` response example](#selectmodel-response) above, or [read all the details about `inputSpecification` and `inputData` here](link).
* The other items in this request are identical to the [`selectModel` request example above](#selectmodel-request).

Example:
```json
{
  "type": "request",
  "method": "startModel",
  "moduleId": "foo-bar_cheese-model-v1-0",
  "variantId": "503f191e8fcc19729de860ea",
  "kpiId": "cheese-taste-kpi",
  "inputData": {
    "cheese-type": "alp-kase",
    "age": 2.718
  }
}
```

### `startModel` response
Sent by a module to inform the dashboard of its status after a `startModel` request. Several responses may be sent to the same request. So far we have defined two statuses:
* `processing`, sent immediately to acknowledge the `startModel` request and say "I'm working on it", and
* `success`, sent when the KPI calculation has been successfully finished.

(TODO: Review statuses and consider adding a `failed` status or similar.)

Example:
```json
{
  "type": "response",
  "method": "startModel",
  "moduleId": "foo-bar_cheese-model-v1-0",
  "variantId": "503f191e8fcc19729de860ea",
  "kpiId": "cheese-taste-kpi",
  "status": "processing"
}
```

### `modelResult` message
This message is sent by modules to the dashboard after successful calculation of a KPI to report the KPI value and any other results. Note that the dashboard is expecting BOTH a `startModel` response with `success` status and one or more `modelResult` messages.

Notes:
* The `outputs` variable is always a list, even if there is only one item to output.
* In the example below the `outputs` list only contains a value for the requested KPI, but we can imagine applications where we want to send along auxiliary information, such as additional facts and figures, charts, geographical data, etc. The set of allowed outputs can (and probably will) be expanded in response to requirements of coming modules.

Example:
```json
{
  "method": "modelResult",
  "type": "result",
  "moduleId": "foo-bar_cheese-model-v1-0",
  "variantId": "503f191e8fcc19729de860ea",
  "kpiId": "cheese-taste-kpi",
  "outputs": [
    {
      "type": "kpi",
      "value": 42,
      "info": "Cheese tastiness",
      "unit": "ICQU (International Cheese Quality Units)"
    }
  ]
}
```