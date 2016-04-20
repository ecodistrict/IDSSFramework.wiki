## This is an example of a data module querry

Data module can communicate with the dashboard and the modules by sending JSON encoded messages back and forth on an IMB hub. This page goes through a basic example to do it.

You may also be interested in
* [[How to send messages]] (IMB topics: federation, events, clients. Encoding of messages.)
* [The full specification of message types](Messaging-reference)
* [[Input specifications]]


### getData request
To communicate with the dataModule, you need to subscribe to 'data' event. The data module will respond to the eventId passed as parameter.
The `getData' request is module specific. 

```json
{
  "method": "getData",
  "type": "request",
  "userId": "cstb",
  "caseId": "hovsjo",
  "variantId": "greenfactoralt2",
  "moduleId": "Stockholm_Green_Area_Factor",
  "calculationId": "3",
  "eventId": "trout"
}
```

### dataModule response
Sent by the data module to the dashboard or the module that ask for data.
The data Module time response will depend on the loading charge and the size of the data requested.

```json
{
  "type": "response",
  "method": "getData",
  "userId": "cstb",
  "moduleId": "foo-bar_cheese-module-v1-0",
  "variantId": "503f191e8fcc19729de860ea",
  "caseId": "hovsjo",
  "calculationId": "3",
  "status": "success",
  "data": xxx
}
```

### save complex kpi request
You can save or get complex kpi from the dataModule.
You need to subscribe to 'data' event and the answer will be sent as an "eventId" signal.

```json
{
  {
        "moduleId": "SP_LCA_v4.0",
        "variantId": "greenfactoralt1",
        "caseId": "hovsjo",
        "userId": "cstb",
        "eventId": "trout",
        "kpiId": "change-of-primary-energy-use-per-heated-area",
        "kpiValueList": [{
            "type": "building",
            "gml_id": "NAME_ID_000",
            "kpiId": "change-of-primary-energy-use-per-heated-area",
            "kpiValue": -8155771.9535738109
        },
            {
                "type": "building",
                "gml_id": "NAME_ID_001",
                "kpiId": "change-of-primary-energy-use-per-heated-area",
                "kpiValue": -9294355.020351842
            }],
        "method": "setKpiResult",
        "type": "request"
    }
}
```

### get complex kpi request
You can save or get complex kpi from the dataModule.
You need to subscribe to 'data' event and the answer will be sent as an "eventId" signal.

```json
{
  "moduleId": "dashboard",
  "variantId": "greenfactoralt1",
  "caseId": "hovsjo",
  "userId": "cstb",
  "method": "getKpiResult",
  "kpiId": "change-of-primary-energy-use-per-heated-area",
  "type": "request",
  "eventId": "trout"
}
```

### get "generic" geoJSON request
You can save get a geoJSON data from dataModule, that inclu geometries or/and properties.
You need to subscribe to 'data' event and the answer will be sent as an "eventId" signal.

REQUEST:

```json
{
  "moduleId": "dashboard",
  "variantId": "lcalccalt4b",
  "caseId": "hovsjo",
  "userId": "cstb",
  "method": "getGeojson",
  "type": "request",
  "eventId": "trout",
  "element_type_filter": "building"
}
```

"element_type_filter" is the type of feature you wa,t as a result. For now, only building are available. Also note that only the gml_id is added to the response as property.


RESPONSE:
```json
{
  "moduleId": "dashboard",
  "variantId": "greenfactoralt1",
  "caseId": "hovsjo",
  "userId": "cstb",
  "method": "getKpiResult",
  "kpiId": "change-of-primary-energy-use-per-heated-area",
  "type": "request",
  "eventId": "trout",
  "status": "success",
  "data": xxx_geoJSON_data_xxx
}
```
