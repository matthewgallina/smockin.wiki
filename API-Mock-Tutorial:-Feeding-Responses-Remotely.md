In this section we will explore how to create a mock that returns 'queued up' responses, where the queued responses are fed in from an external source.

To expand, this type of mock utilizes 2 endpoints:

* The mock itself (i.e **GET /helloworld**), which the consumer will call.
* An inbuilt endpoint **http://localhost:8000/proxy** which the responses **GET /helloworld** will eventually return are posted to.

***

### Creating the Mock

TODO


curl -H "Content-Type: application/json" -X POST -d '{"path":"/wait", "method":"POST", "httpStatusCode":200, "responseContentType":"application/json", "body":"{\"name\":\"The wait is over\"}"}' http://localhost:8000/proxy