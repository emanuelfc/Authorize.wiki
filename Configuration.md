# Configuration

The Configuration tab allows the user to configure global rules for Authorize. These rules are applied to all respective requests or responses of Authorize.

## Modifiers

Modifiers allow the user to freely modify the requests sent by Authorize. These modifiers are Global Modifiers, meaning that they will be applied to ALL requests before being sent to the server.

![](https://github.com/emanuelfc/Authorize/blob/main/static/screenshots/configuration-tab.png)

Authorize currently supports the following Modifier operations:
* Add
  * Header
  * Cookie
  * URL Parameter
  * URL Parameter in Body
  * JSON Parameter
* Remove
  * Header
  * Cookie
  * URL Parameter
  * URL Parameter in Body
  * JSON Parameter
* Match & Replace
  * Request
  * Header
  * Header Value
  * Body
  * Cookie
  * URL Parameter
  * URL Parameter in Body
  * JSON Parameter

![](https://github.com/emanuelfc/Authorize/blob/main/static/screenshots/modifier-types.png)

## Enforcement Rules

Enforcement Rules specify how responses

![](https://github.com/emanuelfc/Authorize/blob/main/static/screenshots/enforcement-rules-section.PNG)

## Interception Rules

Interception rules specify which HTTP Messages Authorize should intercept. This is divided into two types - HTTP Message Rules and Tool Rules.

![](https://github.com/emanuelfc/Authorize/blob/main/static/screenshots/interception-rules-add-rule.PNG)

### HTTP Message Rules

HTTP Message Rules specify which types of HTTP Messages, Requests or Responses, should be intercepted by Authorize

HTTP Message Rules is able to examine the following locations

* Request
  * Request
  * Header
  * Body
  * Domain Name
  * URL
  * Path
  * HTTP Method
  * Protocol
* Response
  * Response
  * Header
  * Body
  * Status Code

![](https://github.com/emanuelfc/Authorize/blob/main/static/screenshots/interception-rules-add-rule.png)

### Tool Rules

Burp contains a wide array of Tools which can be intercepted by Authorize. By default it only intercepts proxy messages.

Tool Rules currently supports the following tools:
* Suite
* Target
* Proxy
* Scanner
* Intruder
* Repeater
* Sequencer
* Extender - Intercept Messages from other Extensions

## Content Similarity Rule

![](https://github.com/emanuelfc/Authorize/blob/main/static/screenshots/content-similarity-section.PNG)

This was added as an attempt at minimizing the amount of Unknown Enforcement Status' when Authorize cannot correctly determine if the server's response contains any unauthorized information, indicative of a possible Authorization or Access Control flaw.

It currently implements the following algorithms:
* Jaro Winkler Distance
* Jaccard Distance
* Cosine Distance
* Equals
* Hamming Distance
* Levenshtein Distance

![](https://github.com/emanuelfc/Authorize/blob/main/static/screenshots/content-similarity-section-showing-algorithms.png)


If you wish, you can simply ignore this functionality, as the default setting is to simply check if the original Message's Response Body is equal to the Principal's Response body.