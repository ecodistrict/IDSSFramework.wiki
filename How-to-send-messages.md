Messages are sent between modules and the dashboard through an IMB hub. See e.g. [ECODISTR-ICT D4.234](http://ecodistr-ict.eu/wp-content/uploads/2014/06/ECODISTR-ICT-D4-234-IDSS-Technical-Design-+-GUI-+-KPIs.pdf) for an introduction.

## IMB clients in several languages
The dashboard and the modules need to use an IMB client. There are clients available in C++, C#, Delphi, Java, Node.js, and Python 3.

* Python [IMB client source code](https://github.com/ecodistrict/pyimb/) and the [documentation](http://pyimb.readthedocs.org/en/latest/) may be useful resources if you want to understand the inner workings.

## Use federation `ecodistrict`
Connecting to the IMB hub, use the federation `ecodistrict`. What this does is simply to prepend `ecodistrict.` to all the event names used. Using the Python client, a module implementation should do something like this:

```python
c = imb.Client(host, port, owner_id, owner_name, federation='ecodistrict')
m = c.subscribe('modules') # listen to 'ecodistrict.modules'
```

## Event names: `modules` and `dashboard`
We have so far defined two events, `modules` and `dashboard`.

* The dashboard sends things to modules on the `modules` event, so modules must subscribe to it.
* Modules sends things to the dashboard on the `dashboard` event, so the dashboard must subscribe to that.

Easy as pie!

## How to send messages through the IMB hub
By default, messages are sent as IMB events of the kind `ekNormalEvent`. The payload is in each case a JSON string. (See http://json.org/). To be perfectly explicit, here is a simple example using the [Python IMB client](https://github.com/ecodistrict/pyimb/):

```python
# Python 3 code (strings are unicode objects!)

modules = client.publish('modules')
message = '{"type": "request", "method": "getModules"}' 
payload = imb.encode_string(message)
modules.signal_event(imb.ekNormalEvent, payload)
```

The payload is a byte array encoded by calling `imb.encode_string()`. The details of how to produce this byte array are slightly different in different IMB clients, but it should be pretty obvious from one of the examples in your IMB client.