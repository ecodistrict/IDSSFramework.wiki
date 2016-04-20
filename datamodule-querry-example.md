## This is an example of a data module querry

Data module can communicate with the dashboard and the modules by sending JSON encoded messages back and forth on an IMB hub. This page goes through a basic example to do it.

You may also be interested in
* [[How to send messages]] (IMB topics: federation, events, clients. Encoding of messages.)
* [The full specification of message types](Messaging-reference)
* [[Input specifications]]


### getData request
To communicate with the dataModule, you need to subscribe to 'data' event. The data module will respond to the eventId passed as parameter.

There's 3 way to get data:

Fist, the `getData. Requests are module specific. 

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

