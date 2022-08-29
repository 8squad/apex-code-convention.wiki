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




```apex
public virtual class IntegrationEnvironmentException extends Exception {}
public class UnknownEnvironmentSettingsException extends IntegrationEnvironmentException {}
public class MissingEnvironmentSettingsException extends IntegrationEnvironmentException {}
public class MissingEnvironmentMetadataException extends IntegrationEnvironmentException {}


/**
 * @description Caches custom settings record for small speed boost.
 */
@TestVisible
private static Integration_Settings__c integrationSettings {
	get {
		if (integrationSettings == null) {
			integrationSettings = Integration_Settings__c.getInstance();
		}
		return integrationSettings;
	}
	set;
}

/**
 * @description Transforms integrationSettings record into a Map<String, String> with field names (without __c) as keys and field values (or default values if blank) as values.
 */
@TestVisible
private static Map<String, String> integrationSettingsMap {
	get {
		if (integrationSettingsMap == null) {
			integrationSettingsMap = new Map<String, String>();
			for (Schema.SObjectField field : Schema.SObjectType.Integration_Settings__c.fields.getMap().values()) {
				Schema.DescribeFieldResult dfr = field.getDescribe();
				if (!dfr.isCustom()) {
					continue;
				}
				String fieldName = dfr.getLocalName().left(dfr.getLocalName().length() - 3);
				String val = integrationSettings.get(field);
				if (val == null) {
					val = dfr.getDefaultValue();
				}
				integrationSettingsMap.put(fieldName, val);
			}
		}
		return integrationSettingsMap;
	}
	set;
}

/**
 * @description Given an environment, returns the URL for that environment.
 * @param {String} environment - The name of the enviornment to use. This should match the Custom Settings field name without __c
 */
public static String getIntegrationEnvironmentUrl(String environment) {
	if (!integrationSettingsMap.containsKey(environment)) {
		String msg = 'Unknown Integration Environment "' + environment + '" - see Integration Settings custom setting';
		System.debug(System.LoggingLevel.ERROR, msg);
		Exception ex = new UnknownEnvironmentSettingsException(msg);
		ex.setMessage(msg);
		throw ex;
	}

	String environmentName = integrationSettingsMap.get(environment);

	if (String.isBlank(environmentName)) {
		String msg = 'Integration Environment is blank for environment "' + environment + '" - see Integration Settings custom setting';
		System.debug(System.LoggingLevel.ERROR, msg);
		Exception ex = new MissingEnvironmentSettingsException(msg);
		ex.setMessage(msg);
		throw ex;
	}

	Integration_Environment__c environmentRecord = Integration_Environment__c.getInstance(environmentName);

	if (environmentRecord == null) {
		String msg = 'No Custom Medata record for Integration Environment setting "' + environment + '" - see Integration Settings custom setting/metadata';
		System.debug(System.LoggingLevel.ERROR, msg);
		Exception ex = new MissingEnvironmentMetadataException(msg);
		ex.setMessage(msg);
		throw ex;
	}

	return env.URL__c;
}
```