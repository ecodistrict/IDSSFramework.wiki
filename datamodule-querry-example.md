## This is an example of a data module querry

Data module can communicate with the dashboard and the modules by sending JSON encoded messages back and forth on an IMB hub. This page goes through a basic example to do it.

You may also be interested in
* [[How to send messages]] (IMB topics: federation, events, clients. Encoding of messages.)
* [The full specification of message types](Messaging-reference)
* [[Input specifications]]


### getData request
To communicate with the dataModule, you need to subscribe to 'dataModule'
The `getData` request is sent by the dashboard or a module to querry for json data. It looks like this:

```json
{
  "method": "getData",
  "type": "request",
  "moduleId": "foo-bar_cheese-module-v1-0",
  "variantId": "503f191e8fcc19729de860ea",
  "inputData": 
  {
    "element-id-filter": ["gmlID1753", "gmlID1752"],
    "element-type-filter": "building",
    "boundingbox-filter":  [-10.0, -10.0, 10.0, 10.0],
    "LOD-filter": 0,
    "properties-Filter": ["yearOfConstruction", "2DGeometry"]
  }
}
```

Some notes:
* `moduleId` is the identity of the module in the IDSS Framework. It must be unique and must be a [web-friendly string](Messaging-reference#web-friendly-strings).
* `variantId` is a string used for identification in the dashboard. It must be returned in the response so the dashboard knows what do with it.
* 'inputData' is a filters list of what the module need.
 - 'element-id-filter' is used if you want a specific element data.
 - 'element-type-filter' is the type all elements you will querry. It based on a cityGML format and include, for example : building, road, vegetation. Use "All" if you want to querry all available features.
 - 'boundingbox-filter' is a coordinate filter. It's a rectangle [minX, minY, maxX, maxY] defined in WGS84 (latitude, longitude) format.
 - 'LOD-filter' [optional] means level of details, and could be used to querry specific detailed information. It goes from 0 to 4 and it based on cityGML standard.
 - 'properties-Filter' [optional] is used to querry on or multiple specific properties. You could use all the attributes definied in cityGML (basic and ADE spécification). If a module needs a spécific data not available trhought standard citGML, we could add it in the "EcodistrictADE". Use "2DGeometry" or "3DGeometry" if you also want to querry 2D or 3D geometries. 

NOTE : You're should either use 'element-id-filter' or 'element-type-filter' + 'boundingbox-filter' to avoid confusion. If you using both; you'll received elements data that qualify to one OR the other filter.


### dataModule response
Sent by the data module to the dashboard or the module that ask for data.
The data Module time response will depend on the loading charge and the size of the data requested.

Example processing:

{
  "type": "response",
  "method": "startModule",
  "moduleId": "foo-bar_cheese-module-v1-0",
  "variantId": "503f191e8fcc19729de860ea",
  "kpiId": "cheese-taste-kpi",
  "status": "processing"
}

Example failed:

{
  "type": "response",
  "method": "startModule",
  "moduleId": "foo-bar_cheese-module-v1-0",
  "variantId": "503f191e8fcc19729de860ea",
  "kpiId": "cheese-taste-kpi",
  "status": "failed",
  "info": "This cheese is so lousy I won't even respond!"
}
```json
{
  "method": "getData",
  "type": "request",
  "moduleId": "foo-bar_cheese-module-v1-0",
  "variantId": "503f191e8fcc19729de860ea",
  "inputData": 
  {
    "element-type-filter": "building",
    "boundingbox-filter":  [-10.0, -10.0, 10.0, 10.0],
    "LOD-filter": 0,
    "properties-Filter": ["yearOfConstruction", "2DGeometry"]
  }
}
```