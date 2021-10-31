# Authorize Menu Options

Authorize offers several actions via Burp's Extension Menu (when right-clicking on a request, response or proxy row, a Menu will appear, with an option sub-menu 'Extension' which will contain all options registered by Burp Extensions) to help during testing.

![](https://github.com/emanuelfc/Authorize/blob/main/static/screenshots/authorize-burp-menu.png)

## Session

![](https://github.com/emanuelfc/Authorize/blob/main/static/screenshots/authorize-burp-menu_session-options.png)

### Set Session

**Cookies Session Handler**

All of the selected Request or Response cookies will be used as the Principal's Cookies.

**Match & Replace Session Handler**

Sets the replace value - the Session Token - from the selected Request or Response.
If a Request is selected, it will extract the value according to the Location and Match of the Session Handler.
If a Response is selected and if a Response Session Extractor is configured, it will extract the session token according to the extractor settings.

### Set Session (Selection)

Identical to "Set Session" but instead will only take into account the users selection - the selection becomes the new replace value, the new session token of the respective Session Handler.

### Update Session

**Cookies Session Handler**

Will only update the specified Cookies in the Session Handler. Does not include any others in the selected Request or Response.

**Match & Replace Session Handler**

Similar to "Set Session".

## Make Request as Principal

Modifies the selected request as if it was performed by the selected Principal (applying all respective rules).

Useful when trying to quickly create authenticated requests as different Principals. Instead of having to manually inject each Principal's session, such as Cookies or Authorization Header, in the request, you can automatically perform this action by simply selecting the desired Principal. Also has the additional advantage of applying per-Principal modifiers if the user desires.

It applies the following operations in order:
* Applies Global Modifier Rules
* Inserts selected Principal Session (by executing all enabled Session Handlers on the request)
* Applies Principal Modifier Rules

## Send as Principal

Identical to "Make Request as Principal" except the request is immediately sent.

Useful when trying to quickly send authenticated requests as different Principals.

## Impersonate Principal

Impersonate Principal, as the name implies, allows you to impersonate another Principal.
Intercepted requests by Authorize will be sent as authenticated requests of the selected Principal instead of the originating Principal - allowing you to be operating under one Principal's identity while the requests are sent as another.

This proves itself useful when attempting to perform multiple requests from one user in the Web Application, but sending the requests as another. (Eliminating the need to manually making each request as the desired user)

For example:

You are currently logged in as an Administrator in the Web Application in your Web Browser. While using the web app, Burp is intercepting the Administrator requests, but Authorize is impersonating a Normal user, modifying them and making them as if they were coming from a Normal user. This allows you to identify potential features which should only be available to an Administrator, but the Web Application is accepting and performing these restricted operation coming from a Normal user.

## Add Private Info (Selection)

Inserting Private Info into a Principals settings can become cumbersome when faced with multiple and vast amounts of information - you would need to manually type or copy the desired information, go to the Principals tab and select the desired Principal, and then add the Private Info. To solve this, or rather facilitate this process, you can simply select the desired information and Principal, and it will be automatically added.

## Create Test From Request

Saves the selected request as Test in the Tests tab of Authorize.
