# 

When building integrations in Salesforce, you generally want your sandboxes to communicate with the integration's test endpoints, and your production environment to communicate with the integration's live endpoints. While this can be achieved in multiple ways, this document lays out an opinionated best-practice for doing so.

## Config As Code

A common practice in larger and more complex projects is to codify configuration elements. The idea is to store all your configuration in the codebase, allowing you to quickly and easily replicate your entire system. It's not just a matter of versioning, it also helps spinning up new sandboxes, scratch orgs, or any situation where you're moving new code into an instance. The more you have codified, the less manual setup is required.

## The Twelve Factors #3 - Config

A seemingly conflicting concept comes from [The Twelve Factor App](https://12factor.net/)'s section on config. This states that in the modern era, when developing apps or software-as-a-service, anything that might vary between environments should be stored within that environment as config, not stored in code. One example is credentials to external services.

## Combining the two

How do we reconcile these two ideals? We do both. We decide very carefully what is 'config' - that which changes between environments, and what is 'code' - that which does not change between environments (or at least can be added to the codebase and deployed universally).

The solution is to codify everything _except the decision on which endpoint to use_.

The end result looks like this:

* Include all of the necessary classes for the integration
* Include all the remote site settings for both live and test endpoints
* Use Custom Metadata (which contains data that you can deploy) to store both live and test endpoints
* Use a single Custom Setting (which contains data that cannot be deployed) with a checkbox for each integration to determine if the live endpoint is to be enabled.
    * Specifically, checking the box enables the production endpoint. It is done this way because the box will be 'unchecked' upon first deployment, or if a record does not exist (even if the default is checked). This means that a code deployment to a sandbox environment or the first deployment of that field to Production will have the setting disabled, thus using the test endpoint. Thus the codebase is 'safe' to deploy to a new environment, and the live endpoint can be enabled by a single checkbox in the production environment after deployment.

