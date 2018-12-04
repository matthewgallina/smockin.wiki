
* Open **http://localhost:8000/** in your browser.
* Under the **HTTP** tab click the **New HTTP Endpoint** button.
* From the **New HTTP Endpoint** page: 

   * Enter **/helloworld** under the **Path** field
   * Select **GET** under the **Method** field
   * Ensure **HTTP Sequenced Based** is selected as the mock type.

* Click the **Add Seq Response** button
* In the **New Sequenced Response** window enter:

   * **application/json** as the **Content Type**
   * **200** as the **HTTP Status Code**
   * **{ "msg" : "Hello World!" }** in the **Response Body**
   * Set **Occurrence** to **1**
   * Leave the **Response Headers** empty.

* Click the **Add** button (which will close the window).
* Finally click **Save** button on the **New HTTP Endpoint** page.
* From the **HTTP** tab in the dashboard you should be able to see the new mock **/helloworld**. 
* Clicking on this will reveal the **Deployment Status** to be **PENDING**.
* To deploy this, click the **play** button to start the mock server.

* Finally 
