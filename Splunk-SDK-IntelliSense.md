When developing integrations using [Splunk Enterprise SDKs](https://dev.splunk.com/enterprise/downloads) like the [Python](https://github.com/splunk/splunk-sdk-python/releases) or [JavaScript](https://github.com/splunk/splunk-javascript-logging/releases) SDK, Visual Studio Code can automatically provide [IntelliSense](https://code.visualstudio.com/docs/editor/intellisense).

# Splunk Enterprise Python SDK IntelliSense

## Getting Started
A comprehensive guide to getting started with the Splunk Enterprise Python SDK is available at [dev.splunk.com](https://dev.splunk.com/enterprise/docs/python/sdk-python/gettingstartedpython) including installation instructions, documentation, and examples.

## Adding the Splunk Enterprise Python SDK to your Splunk App or Add-on

The Splunk Enterprise Python SDK can be packaged within your Splunk app or add-on.

#### Step 1 - copy the `splunklib` folder from the SDK to the following location:

    $SPLUNK_HOME/etc/apps/your_app_name/bin/lib

#### Step 2 - append the `sys.path` in your Python code:

    import sys, os
    sys.path.insert(0, os.path.join(os.path.dirname(__file__), "..", "lib"))

#### Step 3 - import the desired module

The following is an example for a custom search command:

    from splunklib.searchcommands import dispatch, GeneratingCommand, Configuration, Option, validators

Visual Studio Code will provide IntelliSense for the SDK

[[images/sdk-python.gif]]

# Splunk Enterprise JavaScript SDK IntelliSense

## Getting Started

A comprehensive guide to getting started with the Splunk Enterprise JavaScript SDK is available at [dev.splunk.com](https://dev.splunk.com/enterprise/docs/javascript/sdk-javascript/gettingstartedsdkjavascript) including installation instructions, documentation, and examples.



### Install Visual Studio Code Debugger for Google Chrome (optional)

The [Visual Studio Code debugger extension for Google Chrome](https://marketplace.visualstudio.com/items?itemName=msjsdiag.debugger-for-chrome) allows you to debug your JavaScript code in the Google Chrome browser, or other targets that support the Chrome DevTools Protocol.

