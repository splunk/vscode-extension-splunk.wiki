This extension introduces the following settings in Visual Studio Code:

## Spec File Settings
* `File Path` (optional) - path to custom Splunk Enterprise .spec files
    * The extension reads Splunk Enterprise .spec files to provide IntelliSense code-code completion and Linting.
    * Copies of Splunk Enterprise 7.3 and 8.0 .spec files are shipped with the extension.
* `File Version` - this setting is ignored if a Spec File Path is provided.
* `Trim Equal Sign Whitespace` - when auto-completing settings, trim whitespace around the '=' sign. For example, key = value will become key=value.

## Command Settings
* `Splunk Enterprise REST URL` - used to communicate to the Splunk Enterprise REST API.
    * Example: https://localhost:8089
* `Token` - Splunk Enterprise token used for authentication. Refer to the Splunk Enterprise documentation for more information about tokens at [https://docs.splunk.com/Documentation/Splunk/latest/Security/UseAuthTokens](https://docs.splunk.com/Documentation/Splunk/latest/Security/UseAuthTokens)

## View Settings
* `Enable Splunk Enterprise Explorer` - toggles visibility of the Splunk Enterprise Explorer view container in the activity bar.

## Reports
* `Splunk Enterprise Search Head URL` - the URL of the Splunk Enterprise Search Head or Search Head Cluster.  This URL is used to display embedded reports in Visual Studio Code
* `View Refresh Interval` - an interval, in seconds, specifying how often to refresh embedded report views. 

## Search
* `Search Output Mode` - Controls how Splunk Enterprise search results are rendered in the Output panel.