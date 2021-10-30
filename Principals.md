# Principals

The Principals tab allows for the configuration of Principals, or more commonly users.

Each Principal can have a set of Session Handlers, Private Information or Modifiers, which are specified in their respective section, each with a different purpose.

## Session Handlers

Session Handlers are responsible for managing a user's Session.

![](INSERT IMAGE OF SESSION HANDLER)

## Private Information

Users may have Private Information, which may or may not be exclusive to them but currently we assume that only the user is able to access this data.
By specifying the user's Private Information, Authorize is better able to determine if the server's response contain any unauthorized information, or leakage, from other Principals, and therefore better detect Authorization and Access Control flaws.

![](INSERT IMAGE OF PRIVATE INFORMATION)

## Modifiers

You can create specific Principal Request Modifiers, allowing you to change a Principal's Request before being sent to the server.
These modifiers are applied AFTER the GLOBAL MODIFIERS.

![](INSERT IMAGE OF SESSION HANDLER)