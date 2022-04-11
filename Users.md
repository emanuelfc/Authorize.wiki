# Users

The Users tab allows for the configuration of Users, or more commonly users.

Each User can have a set of Session Handlers, Private Information or Users Modifiers, which are specified in their respective section, each with a different purpose.

![](https://github.com/emanuelfc/Authorize/blob/main/static/screenshots/users-tab.png)

![](https://github.com/emanuelfc/Authorize/blob/main/static/screenshots/users-add-user.png)

## Session Handlers

Session Handlers are responsible for managing a user's Session. That is, how to properly identify a User's request and where to insert its Session information, or Session Token.

Authorize currently supports 2 types of Session Handlers: Cookies and HTTP Header.

### Cookies

![](https://github.com/emanuelfc/Authorize/blob/main/static/screenshots/session-handler-cookies.png)

The Cookies Session Handler is included by default.

The user can specify cookies for the selected User, which will be inserted when creating the User's request. If the request contains cookies with the same name, Authorize will update the request cookies values with the ones in the Cookies Session Handler. Additionally, it will not delete any extra cookies, keeping them in the User's request.

Cookies are automatically updated from each "Set-Cookie", if possible.

### HTTP Header

You can also add a HTTP Header containing a user's session token.

![](https://github.com/emanuelfc/Authorize/blob/main/static/screenshots/session-handler-add-header.jpg)

## Private Information

Users may have Private Information, which may or may not be exclusive to them but currently we assume that only the user is able to access this data.
By specifying the user's Private Information, Authorize is better able to determine if the server's response contain any unauthorized information, or leakage, from other Users, and therefore better detect Authorization and Access Control flaws.

## Modifiers

Modifiers allow the user to freely modify the requests sent by Authorize. You can create specific User Request Modifiers, which are per-User Modifiers, allowing you to change a User's Request before being sent to the server.
These modifiers are applied AFTER the GLOBAL MODIFIERS (Information about Global Modifiers available at Configuration - Modifiers)

(Detailed info about Modifiers in Configuration - Global Modifiers)