### How to send messages through the IMB hub
By default, messages are sent as IMB events of the kind `ekNormalEvent`. The payload is in each case a JSON string. (See http://json.org/). To be perfectly explicit, here is a simple example using the [Python IMB client](https://github.com/ecodistrict/pyimb/):

```python
# Python 3 code (strings are unicode objects!)

models = imb_client.publish('models')
message = '{"type": "request", "method": "getModels"}' 
payload = imb.encode_string(message)
models.signal_event(imb.ekNormalEvent, payload)
```

The payload is a byte array encoded by calling `imb.encode_string()`. The details of how to produce this byte array are slightly different in different IMB clients, but it should be pretty obvious from one of the examples in your IMB client.