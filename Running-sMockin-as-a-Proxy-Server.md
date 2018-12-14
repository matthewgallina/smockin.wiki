Sometimes pointing parts of an existing application to a mock server can tricky. Say for example, **Application A** needs to talk to some new services in **Application B**, chances are there will only by a single configurable url from A to B.  

To help address this scenario, sMockin can be configured to sit in the middle of **A** and **B**, running as a proxy server. sMockin will continue to route any calls from **A** to **B** unless the call from **A** matches a defined mock in which case the mock will be used in place.

This can be useful in the following 2 scenarios:

- Where a brand new service is required and therefore not present in the destination. 
- Where there is a need to override the behavior of an existing HTTP service.


TODO
