# Principals

The Principals tab allows for the configuration of Principals, or more commonly users.

Each Principal can have a set of Session Handlers, Private Information or Modifiers, which are specified in their respective section, each with a different purpose.

![](https://github.com/emanuelfc/Authorize/blob/main/static/screenshots/principals.PNG)

It includes the default principals:
* No Auth - Represents a Principal that is unauthorized - Automatically removes Cookies and Authorization Header.
* Anonymous - Represents an Anonymous or Normal user.

## Session Handlers

Session Handlers are responsible for managing a user's Session. That is, how to properly identify a Principal's request and where to insert its Session information, or Session Token.

![](INSERT IMAGE OF SESSION HANDLER)

Authorize currently supports 2 types of Session Handlers: Cookies and Match & Replace.

### Cookies

![](https://github.com/emanuelfc/Authorize/blob/main/static/screenshots/session-handler_cookies.png)

The user can specify cookies for the selected Principal, which will be inserted when creating the Principal's request. If the request contains cookies with the same name, Authorize will update the request cookies values with the ones in the Cookies Session Handler. Additionally, it will not delete any extra cookies, keeping them in the Principal's request.

Cookies are automatically updated from each "Set-Cookie".

### Match & Replace

You can also add a Match & Replace based Session Handler, which, as the name implies, will simply perform a Match & Replace action in order to insert the Principal's Session Token in its request.

![](https://github.com/emanuelfc/Authorize/blob/main/static/screenshots/session-handler_match-and-replace.png)

It currently supports the following Match & Replace operations:
* Body
* Cookie
* Header (Value)
* JSON Parameter (Value)
* Request
* URL Parameter (Value)
* URL Parameter in Body (Value)

![](https://github.com/emanuelfc/Authorize/blob/main/static/screenshots/session-handler_match-and-replace_types.png)

Another feature of the Match & Replace Session Handler is its ability to dynamically update its Session Token (the replace value) whenever possible, if enabled.
To do this add a response session extractor, by clicking the button "Add Response Session Extractor", which will enable new section, allowing you the specify how to extract the the session handler's session token.

![](https://github.com/emanuelfc/Authorize/blob/main/static/screenshots/session-handler_response-session-extractor.png)

It currently supports the following types:
* Body
* Cookie
* Header (Value)
* JSON Parameter (Value)

![](https://github.com/emanuelfc/Authorize/blob/main/static/screenshots/session-handler_response-session-extractor_types.png)

## Private Information

Users may have Private Information, which may or may not be exclusive to them but currently we assume that only the user is able to access this data.
By specifying the user's Private Information, Authorize is better able to determine if the server's response contain any unauthorized information, or leakage, from other Principals, and therefore better detect Authorization and Access Control flaws.

![](https://github.com/emanuelfc/Authorize/blob/main/static/screenshots/principals_private-info.PNG)

## Modifiers

Modifiers allow the user to freely modify the requests sent by Authorize. You can create specific Principal Request Modifiers, which are per-Principal Modifiers, allowing you to change a Principal's Request before being sent to the server.
These modifiers are applied AFTER the GLOBAL MODIFIERS (Information about Global Modifiers available at Configuration - Modifiers)

(Detailed info about Modifiers in Configuration - Modifiers)