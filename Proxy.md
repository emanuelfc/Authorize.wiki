# Proxy

The proxy, located in the proxy tab, is the main component used to analyze Authorization and Access Control related flaws.

The table can be divided in two sections:
* Message
* Principal Messages

![](INSERT PROXY TAB PAINTED DIVIDING THE SECTIONS)

Clicking on any row and column of a specified section will display the selected Message's Request and Response in the Request and Response viewer, down below.

That is:
* Clicking any of the rows on the table, and a Message section column (ID, Host, Method, URL, Status, Time) will display the selected Message's Request and Response in the Request and Response viewer.
* Clicking any of the rows on the table, and one of the principals column will display the selected Principal's Message Request and Response in the Request and Response viewer.

## Messages

The Message section simply details all of the original information of the original messages, Requests and Responses, sent or captured by Burp, when performing a Request - exactly like the normal HTTP History proxy of Burp.

Clicking any of the rows on the table, and a Message section column (ID, Host, Method, URL, Status, Time) will display the selected Message's Request and Response in the Request and Response viewer.


## Principal Messages (and Enforcement Status)

Principal Messages - their Requests and Responses, are located in its respective column, identified by their name

Clicking any of the rows on the table, and one of the principals column will display the selected Principal's Message Request and Response in the Request and Response viewer.

### Enforcement Status

The Principals Message cells contain the Message Enforcement Status - indicating the level of enforcement detected after analyzing the message, or simply, the Authorization Status indicating if the user's Request was authorized or not.
These are color coded for better readability and faster analysis.

![](INSERT LEVELS OF ENFORCEMENT STATUS HERE)

There are currently 6 Enforcement levels:
* Authorized - The Principal request was authorized. This may be a result of the response containing Private Information of other Principals, or the its body is equal to the original intercepted request.
Unauthorized - The Principal request was unsuccessful as result of triggering one of the Enforcement Rules.
* Unknown - Authorize is not able to successfully determine is the Principal's request was successful or not - it is up to the user to manually analyze. May be a result of the response not triggering any of the Enforcement Rules, its body not being equal to the original request, or not being to identify any Private Information of other Principals in the response.
* Same User - Allows us to identify intercepted requests performed by the Principal. For example, if the user performs an authenticated request as a Manager user in the browser, this status identifies that the Message was performed by this user. Additionally, Authorize will ignore this request for this Principal.
* Disabled - The user was disabled by the user and therefore did not perform any request.
* No Message - Principal does not contain any message. May be caused by the user deleting the Principal Message.
* Error - An error occurred during processing and there is no message to display. This status should not happen under any circumstance, but is kept for better user-software feedback.