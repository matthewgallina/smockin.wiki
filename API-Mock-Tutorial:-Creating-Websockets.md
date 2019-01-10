This section covers how to create a **websocket** based mock. 

This works much like the [Feeding Responses Remotely](https://github.com/mgtechsoftware/smockin/wiki/API-Mock-Tutorial:-Feeding-Responses-Remotely) mock type, in that clients connect to the mock websocket endpoint and then receive data pushed from the mock server from a 'queue' of available responses which are fed in from an external source.

Again like [Feeding Responses Remotely](https://github.com/mgtechsoftware/smockin/wiki/API-Mock-Tutorial:-Feeding-Responses-Remotely) the mock therefore consists of 2 parts:

* The mocked websocket itself (i.e **GET /ws**), which the consumer will call and listen to for responses.
* The queue of responses, which can be accessed from within the UI.


***

### Creating the Mock
* Open **http://localhost:8000/** in your browser
* Under the **HTTP** tab click the **New HTTP Endpoint** button
* From the **New HTTP Endpoint** page: 

   * Enter **/ws** under the **Path** field
   * Select **GET** under the **Method** field
   * Select **WebSocket Proxied** as the mock type
   * Leave **Idle Timeout** as **0**
   * Leave **Send Session Id on connect** for now 

* Click the **Save** button
* The new mock **/ws**, should now be present under the **HTTP** tab in the dashboard
* To deploy the mock to the mock server, click the **play** button (or stop and then start if the server is already running)

<br />

### Calling the Mock


TODO