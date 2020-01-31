## Context

When a service provider wants to have access to API Particulier, they fill a request on the Signup application form.

Once the application is validated, the API Particulier team must create and communicate an access token for the service provider.

Here is how to do it.

## Create the token

- visit the [admin panel](https://particulier.api.gouv.fr/admin) and look for a new entry with a red cross indicating that the token has not been generated yet.
- go to the entry details by clicking the `Show` button
- generate the token by clicking the `Generate new API Key` button
- write down the API Key somewhere you can easily discard it

## Wrap the token in a vault

- download and install [Keepass](https://keepass.info/)
- create a new database, you can generate a password using [this website](https://passwordsgenerator.net/)
- write down the database password somewhere you can easily discard it
- add an entry for the API Key, named `API Particulier`, with the URL `https://particulier.api.gouv.fr/api`
- use the previously created API Key as the entry password
- save the vault

## Send the vault to the service provider technical contact

- send an email following [this template](https://docs.google.com/document/d/1n5PNpU1e8GppXKVkfEIjnwYkWGlEBRNHr__Vs1my01Q/edit#heading=h.9d3j3h7g0lgw) to the technical contact you find on the signup application form
- send an SMS with the vault password to the technical contact phone number following [this template](https://docs.google.com/document/d/1n5PNpU1e8GppXKVkfEIjnwYkWGlEBRNHr__Vs1my01Q/edit#heading=h.9d3j3h7g0lgw)
- *note that sometimes, the provided phone number is not a mobile number, send the SMS anyway and let the contact reply to the email with a mobile phone number*
