# Proxy

The proxy, located in the proxy tab, is the main component used to analyze Authorization and Access Control related flaws.

The table can be divided in two sections:
* Message
* Principal Messages and Authorization

![](INSERT PROXY TAB PAINTED DIVIDING THE SECTIONS)

Clicking on any row and column of a specified section will display the selected Message's Request and Response in the Request and Response viewer, down below.

That is:
* Clicking any of the rows on the table, and a Message section column (ID, Host, Method, URL, Status, Time) will display the selected Message's Request and Response in the Request and Response viewer.
* Clicking any of the rows on the table, and one of the principals column will display the selected Principal's Message Request and Response in the Request and Response viewer.

## Messages

The Message section simply details all of the original information of the original messages, Requests and Responses, sent or captured by Burp, when performing a Request - exactly like the normal HTTP History proxy of Burp.

Clicking any of the rows on the table, and a Message section column (ID, Host, Method, URL, Status, Time) will display the selected Message's Request and Response in the Request and Response viewer.


## Principal Messages and Authorization

Principal Messages - their Requests and Responses, are located in its respective column, identified by their name

Clicking any of the rows on the table, and one of the principals column will display the selected Principal's Message Request and Response in the Request and Response viewer.

### Enforcement Status

The Principals Message cells contain the Message Enforcement Status - indicating the level of enforcement detected after analyzing the message, or simply, the Authorization Status indicating if the user's Request was authorized or not.

![](INSERT LEVELS OF ENFORCEMENT STATUS HERE)

There are currently X Enforcement levels:
* 1



