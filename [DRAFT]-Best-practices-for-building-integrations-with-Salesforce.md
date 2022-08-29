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
* Use Custom Metadata (which contains data that you can deploy) to store both live and test endpoints
* Use a single Custom Setting (which contains data that cannot be deployed) with a text box for each integration to determine which endpoint is to be used.

Example source for handling this looks like:

* `Integration_Settings__c`
  * Custom Settings object (hierarchy type). Has a single text field for each integration endpoint which contains the name of the environment to use.

* `Integration_Environment__mdt` - custom metadata object
  * `MasterLabel` - Salesforce buildin field. Contains the 'Name' of the environment, which will be populated in the Custom Settings record to activate this environment.
  * `URL__c` - field which contains the URL for the environment. URL should reference a Named Credential for handling credentials (e.g. `callout:My_Fancy_Environment`).

  Example records:  
  * `Integration_Environment.MFE_Test`
    * `MasterLabel`: `MFETest`
    * `URL__c`: `callout:MFETest`
  * `Integration_Environment.MFE_Prod`
    * `MasterLabel`: `MFEProd`
    * `URL__c`: `callout:MFEProd`

* Named Credentials _can_ be codified if they don't actually contain important credentials. If they do contain important credentials, they MUST NOT be added to the codebase and should be set up manually in the new environment.

