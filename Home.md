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

