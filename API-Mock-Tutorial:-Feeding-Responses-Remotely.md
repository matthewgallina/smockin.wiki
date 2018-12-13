In this section we will explore how to create a mock that returns 'queued up' responses which are fed in from an external source.

To offer furtyher explanation, this type of mock essentially utilizes 2 part:

* The mocked service itself (i.e **GET /helloworld**), which the consumer will call to get any mock data.
* An inbuilt service **/proxy** which is used to feed in responses that are later returned by **GET /helloworld**, when called.

***


### Creating the Mock
* Open **http://localhost:8000/** in your browser
* Under the **HTTP** tab click the **New HTTP Endpoint** button
* From the **New HTTP Endpoint** page: 

   * Enter **/welcome** under the **Path** field
   * Select **GET** under the **Method** field
   * Select **HTTP External Feed** as the mock type
   * Leave **Long Polling Timeout** as **0**

* Click the **Save** button
* The new mock **/welcome**, should now be present under the **HTTP** tab in the dashboard
* To deploy the mock to the mock server, click the **play** button (or stop and then start if the server is already running)

### Calling the Mock

   - Open a terminal window and run the cURL command (or simply open a browser and go to **http://localhost:8001/welcome**): 
      - **curl -i -X GET http://localhost:8001/welcome**

   The call will remainn open awaiting a response from the mock server.

   - Next run the following cURL command:
      - **curl -H "Content-Type: application/json" -X POST -d '{"path":"/welcome", "method":"POST", "httpStatusCode":200, "responseContentType":"application/json", "body":"{\"name\":\"The wait is over\"}"}' http://localhost:8000/proxy**
