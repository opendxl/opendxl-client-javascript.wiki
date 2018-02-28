The OpenDXL JavaScript Client (Node.js) does not have complete feature parity with the
[OpenDXL Python Client](https://github.com/opendxl/opendxl-client-python). The
following functionality is currently missing from the OpenDXL JavaScript Client
(Node.js):

* Synchronous client APIs &mdash; including
  [sync_request](https://opendxl.github.io/opendxl-client-python/pydoc/dxlclient.client.html#dxlclient.client.DxlClient.sync_request)
  and
  [register_service_sync](https://opendxl.github.io/opendxl-client-python/pydoc/dxlclient.client.html#dxlclient.client.DxlClient.register_service_sync)
  &mdash; are not available in the JavaScript Client (Node.js). Unlike with the
  Python client, communication with the broker for JavaScript Client (Node.js)
  methods like
  [connect](https://opendxl.github.io/opendxl-client-javascript/jsdoc/Client.html#connect)
  and
  [subscribe](https://opendxl.github.io/opendxl-client-javascript/jsdoc/Client.html#subscribe)
  is all done asynchronously as well. Due to the asynchronous nature of
  JavaScript and a lack of underlying support for synchronous MQTT operations in
  the [MQTT.js](https://github.com/mqttjs/MQTT.js) library that the JavaScript
  Client (Node.js) depends upon, it is unlikely that synchronous forms of these
  APIs will ever be added to the JavaScript Client (Node.js).
  
* Unlike the Python client, the JavaScript Client (Node.js) does not provide a
  method to configure a separate thread pool for handling incoming messages in
  parallel &mdash; including the
  [incoming_message_thread_pool_size](https://opendxl.github.io/opendxl-client-python/pydoc/dxlclient.client_config.html#dxlclient.client_config.DxlClientConfig.incoming_message_thread_pool_size)
  setting. Message callbacks received by the JavaScript Client (Node.js) are
  processed one at a time via the
  [event loop](https://developer.mozilla.org/en-US/docs/Web/JavaScript/EventLoop).
   
* Client provisioning via a Node.js-based command line interface. Note that the
  JavaScript Client (Node.js) can, however, make use of a configuration
  provisioned with the OpenDXL Python client's
  [command line interface](https://opendxl.github.io/opendxl-client-python/pydoc/basiccliprovisioning.html).
  
* The Python client randomizes the delay between client reconnect attempts.  The
  JavaScript Client (Node.js) currently uses a fixed
  [reconnect_delay](https://opendxl.github.io/opendxl-client-javascript/jsdoc/Config.html#reconnectDelay)
  for reconnect attempts.
  
* Unlike the Python client, the JavaScript Client (Node.js) does not currently
  provide a way to configure the maximum number of
  [connect_retries](https://opendxl.github.io/opendxl-client-python/pydoc/dxlclient.client_config.html#dxlclient.client_config.DxlClientConfig.connect_retries)
  for a client connection. The JavaScript Client (Node.js) will indefinitely
  retry failed connection attempts until a call to either
  [disconnect](https://opendxl.github.io/opendxl-client-javascript/jsdoc/Client.html#disconnect)
  or
  [destroy](https://opendxl.github.io/opendxl-client-javascript/jsdoc/Client.html#destroy)
  is made.
  
* The JavaScript Client (Node.js) only sparingly logs messages &mdash;
  for successful and failed connections &mdash; and only to the
  [console log](https://developer.mozilla.org/en-US/docs/Web/API/Console/log).
  Support for more complete logging, log levels, and pluggable use of logging
  frameworks will be considered for a future release.
