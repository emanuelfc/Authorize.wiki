# Configuration

The Configuration tab allows the user to configure global rules for Authorize.

## Modifiers

## Enforcement Rules

## Interception Rules

### HTTP Message Rules

### Tool Rules

## Content Similarity Rule

...

This was added as an attempt at minimizing the amount of Unknown Enforcement Status when Authorize cannot correctly determine if the server's response contains any unauthorized information, indicative of a possible Authorization or Access Control flaw.

If you wish, you can simply ignore this functionality, as the default setting is to simply check if the original Message's Response Body is equal to the Principal's Response body.