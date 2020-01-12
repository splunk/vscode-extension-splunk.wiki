User generated Python code running in Splunk Enterprise can be debugged using Visual Studio Code.  You get all the things you would expect in a debugger like breakpoints, step in/over code, access to the call stack, variable watchers, and more!

# Prerequisites
* [Splunk Enterprise](http://splunk.com) - running in a data center or even a public cloud
* [Microsoft Visual Studio Code Supporting Add-on for Splunk](https://splunkbase.splunk.com/app/4801/) - this add-on enables Python code running in Splunk Enterprise to be debugged by Visual Studio Code
* [Visual Studio Code](https://code.visualstudio.com/)
* [Visual Studio Code Extension for Splunk](https://marketplace.visualstudio.com/items?itemName=Splunk.splunk) - contains everything you need to get started debugging plus bonus features to interact with Splunk.

# Overview
Logically, there are two components:

1. A machine, like a workstation, running Visual Studio Code
1. A machine running Splunk Enterprise software

Technically these things can run on the same logical machine; however, Visual Studio Code can run on a workstation while Splunk Enterprise runs in a remote data center or even a public cloud.

Each component requires specific software.  The workstation running Visual Studio Code requires the Visual Studio Code Splunk extension.  The server running Splunk Enterprise requires the Visual Studio Code Supporting Add-on for Splunk.

[[images/vscode-components.png]]


# Splunk Configuration

debug.conf

# Debugging on Visual Studio Code