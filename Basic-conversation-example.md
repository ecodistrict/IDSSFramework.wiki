## This is a full example of conversation between a module and the dashboard

Calculation modules and the dashboard communicate by sending JSON encoded messages back and forth on an IMB hub. This page goes through a basic example which should be enough to get you started.

You may also be interested in
* [[How to send messages]] (IMB topics: federation, events, clients. Encoding of messages.)
* [The full specification of message types](Messaging-reference)
* [[Input specifications]]

### `getModules` request
The `getModules` request is sent by the dashboard to gather a list of connected modules. It looks like this:

```json
{
  "method": "getModules",
  "type": "request"
}
```

### `getModules` response
In response to the `getModules` request, all connected modules are expected to tell the dashboard about themselves. The response can look something like this:

```json
{
  "method": "getModules",
  "type": "response",
  "moduleId": "foo-bar_cheese-module-v1-0",
  "name": "Cheese Module",
  "description": "A module to assess cheese quality.",
  "kpiList": [
    "cheese-taste-kpi",
    "cheese-price-kpi"
  ]
}
```

Some notes:
* `moduleId` is the identity of the module in the IDSS Framework. It must be unique and must be a [web-friendly string](Messaging-reference#web-friendly-strings).
* `name` and `description` are shown to end users.
* `kpiList` is a list of ids of KPIs the module can compute. It must be a list even if the module only computes one KPI. In other words, **do this**: `"kpiList": ["cheese-price-kpi"]` and **don't do** `"kpiList": "cheese-price-kpi"`.
* Another note on `kpiList`: The items in the list are ids, so they must be [web-friendly strings](Messaging-reference#web-friendly-strings).

### `selectModule` request
Sent by the dashboard when the end user picks a module to compute a KPI. First an example:

```json
{
  "type": "request",
  "method": "selectModule",
  "moduleId": "foo-bar_cheese-module-v1-0",
  "variantId": "503f191e8fcc19729de860ea",
  "kpiId": "cheese-taste-kpi"
}
```

Notes:
* `kpiId` is the id of the KPI to compute (surprise). Note that it's in singular: If one module is selected to compute several different KPIs, the dashboard sends a separate `selectModule` request for each KPI.
* `moduleId` is the id previously stated in the `getModules` response. Only the module with that moduleId is expected to respond.
* `variantId` is a string used for identification in the dashboard. It must be returned in the response so the dashboard knows what do with it.

### `selectModule` response
Sent by a module to inform the dashboard what inputs are needed to compute the KPI.

Notes:
* `moduleId` indicates which module is selected. Only that module should respond to the request, of course.
* `inputSpecification` is an [input specification](Input-specifications), stating what inputs are needed to compute the KPI.
* Note again that `kpiId` is in singular. A `selectModule` request/response is for one KPI only, and the module may of course return a different `inputSpecification` for each KPI it delivers.
* `variantId` is the same string received in the `selectModule` request used for identification in the dashboard. It must be returned in the response so the dashboard knows what do with it.

Example:

```json
{
  "method": "selectModule",
  "type": "response",
  "moduleId": "foo-bar_cheese-module-v1-0",
  "kpiId": "cheese-taste-kpi",
  "variantId": "503f191e8fcc19729de860ea",
  "inputSpecification": {
    "age": {
      "label": "Age",
      "min": 0,
      "type": "number",
      "unit": "years"
    },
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
}
```

### `startModule` request
Sent by the dashboard to ask a module to start calculating some KPI.

Notes:
* The structure of the `inputData` variable is defined by the `inputSpecification`. See the [`selectModule` response example](#selectmodule-response) above, or [read all the details about `inputSpecification` and `inputData` here](Input-specifications).
* The other items in this request are identical to the [`selectModule` request example above](#selectmodule-request).

Example:
```json
{
  "type": "request",
  "method": "startModule",
  "moduleId": "foo-bar_cheese-module-v1-0",
  "variantId": "503f191e8fcc19729de860ea",
  "kpiId": "cheese-taste-kpi",
  "inputData": {
    "cheese-type": "alp-kase",
    "age": 2.718
  }
}
```

### `startModule` response
Sent by a module to inform the dashboard of its status after a `startModule` request. Several responses may be sent to the same request. So far we have defined two statuses:
* `processing`, sent immediately to acknowledge the `startModule` request and say "I'm working on it",
* `success`, sent when the KPI calculation has been successfully finished, and
* `failed`, sent if the KPI calculation has failed.

Note: The preferred usage of the status messages is to let the `moduleResult` return the `success` status so that the final result and status will be shown in sync in the dashboard.

The `startModule` response can optionally contain an `info` property, a string with additional info to the end user.

Example `processing`:
```json
{
  "type": "response",
  "method": "startModule",
  "moduleId": "foo-bar_cheese-module-v1-0",
  "variantId": "503f191e8fcc19729de860ea",
  "kpiId": "cheese-taste-kpi",
  "status": "processing"
}
```

Example `failed`:
```json
{
  "type": "response",
  "method": "startModule",
  "moduleId": "foo-bar_cheese-module-v1-0",
  "variantId": "503f191e8fcc19729de860ea",
  "kpiId": "cheese-taste-kpi",
  "status": "failed",
  "info": "This cheese is so lousy I won't even respond!"
}
```


### `moduleResult` message
This message is sent by modules to the dashboard after successful calculation of a KPI to report the KPI value and any other results. A status value should always exist in the `moduleResult` message even though `startModule` can be used to send several status updates to the dashboard. The preferred way to use the status notifications is to use `startModule` responses for progress and finally a `moduleResult` message with a `success` status. In this way the previous problem is solved where the status appears in the dashboard before the KPI result.

Notes:
* The `outputs` variable is always a list, even if there is only one item to output.
* In the example below the `outputs` list only contains a value for the requested KPI, but we can imagine applications where we want to send along auxiliary information, such as additional facts and figures, charts, geographical data, etc. The set of allowed outputs can (and probably will) be expanded in response to requirements of coming modules.

Example:
```json
{
  "method": "moduleResult",
  "type": "result",
  "moduleId": "foo-bar_cheese-module-v1-0",
  "variantId": "503f191e8fcc19729de860ea",
  "kpiId": "cheese-taste-kpi",
  "status": "success",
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