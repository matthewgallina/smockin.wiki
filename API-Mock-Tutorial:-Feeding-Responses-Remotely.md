In this section we will explore how to create a mock that returns 'queued up' responses which are fed in from an external source.

To offer furtyher explanation, this type of mock essentially utilizes 2 part:

* The mocked service itself (i.e **GET /helloworld**), which the consumer will call to get any mock data.
* An inbuilt service **/proxy** which is used to feed in responses that are later returned by **GET /helloworld**, when called.

***

### Creating the Mock

TODO


curl -H "Content-Type: application/json" -X POST -d '{"path":"/wait", "method":"POST", "httpStatusCode":200, "responseContentType":"application/json", "body":"{\"name\":\"The wait is over\"}"}' http://localhost:8000/proxy