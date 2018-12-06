Rules in sMockin are a great way to imitate real world behaviour in your HTTP mocks, by allowing you control the responses returned based on specific conditions.

In this section we will explore how to use **Rules** to simulate a simple login webservice.

***

* Open **http://localhost:8000/** in your browser.
* Under the **HTTP** tab click the **New HTTP Endpoint** button.
* From the **New HTTP Endpoint** page: 

   * Enter **/auth** under the **Path** field
   * Select **POST** under the **Method** field
   * Ensure select **HTTP Rules Based** as the mock type on the right hand side
   * Enter **application/json** into the **Default Content Type** field
   * Enter **401** into the **Default HTTP Status Code** field
   * Leave the reminaing fields blank

* Next, click the **Add Rule** button



* Click the **Add** button (which will close the window).
* In the **New Sequenced Response** window enter:

   * **application/json** as the **Content Type**
   * **200** as the **HTTP Status Code**
   * **{ "msg" : "Hello World!" }** in the **Response Body**
   * Set **Occurrence** to **1**
   * Leave the **Response Headers** empty.




* Click the **Add Rule** button


TODO
