# Proxy

![](https://github.com/emanuelfc/Authorize/blob/main/static/screenshots/proxy-tab.jpg)

The proxy, located in the proxy tab, is the main component used to analyze Authorization and Access Control related flaws.

The table can be divided in two sections:
* Message
* User Messages

Clicking on any row and column of a specified section will display the selected Message's Request and Response in the Request and Response viewer, down below.

That is:
* Clicking any of the rows on the table, and a Message section column (ID, Host, Method, URL, Status, Time) will display the selected Message's Request and Response in the Request and Response viewer.
* Clicking any of the rows on the table, and one of the Users column will display the selected User's Message Request and Response in the Request and Response viewer.

## Messages

The Message section simply details all of the original information of the original messages, Requests and Responses, sent or captured by Burp, when performing a Request - exactly like the normal HTTP History proxy of Burp.

Clicking any of the rows on the table, and a Message section column (ID, Host, Method, URL, Status, Time) will display the selected Message's Request and Response in the Request and Response viewer.


## User Messages (and Enforcement Status)

User Messages - their Requests and Responses, are located in its respective column, identified by their name.

Clicking any of the rows on the table, and one of the Users column will display the selected User's Message Request and Response in the Request and Response viewer.

### Enforcement Status

The Users Message cells contain the Message Enforcement Status - indicating the level of enforcement detected after analyzing the message, or simply, the Authorization Status indicating if the user's Request was authorized or not.
These are color coded for better readability and faster analysis.

![](INSERT LEVELS OF ENFORCEMENT STATUS HERE)

There are currently 6 Enforcement levels:
* Authorized: The User request was authorized. This may be a result of the response containing Private Information of other Users, or similar/equal Responses.
* Authorized - Equal Content: The User request was authorized. The Response's Body is equal (byte comparison) to the senders Response.
* Authorized - Similar Content: The User request was authorized. The Response's Body is similar (the % values can be changed in the Content Similary Section) to the senders Response.
* Authorized - Contains Private Info: The User request was authorized. The response contains Private Information from other users.

* Unauthorized: The User request was unsuccessful as a result of triggering one of the Enforcement Rules, or the Response is not similar to the senders response.
* Unauthorized - by Enforcement Rule: The User request was unsuccessful as a result of triggering one of the Enforcement Rules.
* Unauthorized - No Acceptable Similar Content: The User request was unsuccessful since its response is not similar enough to the original user's response.
* Unknown - Authorize is not able to successfully determine is the User's request was successful or not - it is up to the user to manually analyze. May be a result of the response not triggering any of the Enforcement Rules, its body not being equal to the original request, or not being to identify any Private Information of other Users in the response.
* Current User - Allows us to identify intercepted requests performed by the User. For example, if the user performs an authenticated request as a Manager user in the browser, this status identifies that the Message was performed by this user. Additionally, Authorize will ignore this request for this User.
* Disabled - The user was disabled by the user and therefore did not perform any request.
* No Message - User does not contain any message. May be caused by the user deleting the User Message.
* Error - An error occurred during processing and there is no message to display. This status should not happen under any circumstance, but is kept for better user-software feedback.