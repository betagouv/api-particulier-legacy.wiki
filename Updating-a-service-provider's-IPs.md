## Context

IPs are whitelisted by Kong on all the environments, and a list of all the service providers' IPs is used in production.
See [the corresponding ADR] to learn more.
When granting the access to a new service provider, or when their IPs change, you must update the production environment.

## Manually update Kong configuration

In order to avoid provisioning the production environment for each IP change, introducing some downtime, you will manually update the whitelist in the Kong dashboard.

- visit the [Kong dashboard](https://particulier.api.gouv.fr/kong-dashboard/)
- go to the `Plugins` tab
- there are two `ip-restiction` plugins, one for the `api-particulier` upstream, one for the `introspect` upstream
- proceed with the first one, `api-particulier` by clicking on the edit button
- update or add the IP in the whitelist field
- double check that you have not made any mistake, the field is a single and very long line, mistake are very common
- click on the `Save` button once you are 100% sure you made no mistake
- repeat the last 4 steps with the second plugin, `introspect`

## Add or modify the IP in the provisioning

- in the secrets repository, apply the same IPs modifications to the production inventory group vars
- if you add a new IP, add as a comment the service provider name as it is displayed in the [admin panel](https://particulier.api.gouv.fr/admin)
- commit and push the modifications