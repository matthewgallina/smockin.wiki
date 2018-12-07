In the previous section [Applying Rules](https://github.com/mgtechsoftware/smockin/wiki/API-Mock-Tutorial:-Applying-Rules), we creating a simple authentication mock using rules.

In this section we will look at extending the **/auth** endpoint by adding further responses, to help mimic and deliver a more realistic service.

***

### Updating the Mock

* Open **http://localhost:8000/** in your browser
* Under the **HTTP** tab, locate the mock **/auth** and click the **View** button
* From the **HTTP Endpoint** page, click on the **Add Rule** button
* In the **New Rule** window enter the following:

   * **application/json** as the **Content Type**
   * **400** as the **HTTP Status Code**
   * **{"msg" : "username is required"}** in the **Response Body**

* Click on the **Add Rule Condition** button
* In the **New Rule Condition** window:

   * Select **Request Parameter** in the **Match On** field
   * Enter the value **username** in the field just below this
   * Select **Is Missing** in the **Comparator** field
   * Click the **Add Arg** button

* Click the **Done** button and then the **Add Rule** button

You should now see 2 rules in the **HTTP Endpoint** page with this latest rule in 2nd place in the list (i.e **Order** is **2**).




TODO


### Next Step

[Feeding Responses Remotely](https://github.com/mgtechsoftware/smockin/wiki/API-Mock-Tutorial:-Feeding-Responses-Remotely)