User generated Python code running in Splunk Enterprise can be debugged using Visual Studio Code.  You get all the things you would expect in a debugger like breakpoints, step in/over code, access to the call stack, variable watchers, and more!

# Prerequisites
* [Splunk Enterprise](http://splunk.com) - running in a data center or even a public cloud
* [Microsoft Visual Studio Code Supporting Add-on for Splunk](https://splunkbase.splunk.com/app/4801/) - enables Python code running in Splunk Enterprise to be debugged by Visual Studio Code
* [Visual Studio Code](https://code.visualstudio.com/)
* [Visual Studio Code Extension for Splunk](https://marketplace.visualstudio.com/items?itemName=Splunk.splunk) - contains everything you need to get started debugging plus bonus features to interact with Splunk.

# Overview
Logically, there are two components:

1. A machine, like a workstation, running Visual Studio Code
1. A machine running Splunk Enterprise software

Technically these things can run on the same logical machine; however, Visual Studio Code can run on a workstation while Splunk Enterprise runs in a remote data center or even a public cloud.

Each component requires specific software.  The workstation running Visual Studio Code requires the [Visual Studio Code Extension for Splunk](https://marketplace.visualstudio.com/items?itemName=Splunk.splunk).  The server running Splunk Enterprise requires the [Visual Studio Code Supporting Add-on for Splunk](https://splunkbase.splunk.com/app/4801/).

[[images/vscode-components.png]]

## Workflow
First, on the Splunk Enterprise side, you will need to add a few lines of Python code to the component you want to debug.  These lines of code enable the Visual Studio Code debugger to connect and debug the Python code running in Splunk Enterprise.

Next, start the component you want to debug on the Splunk Enterprise server.  For instance, if you are debugging a modular input, create an instance of the input and enable it.  If you are debugging a custom search command, start a Splunk search and invoke the command.  If you are debugging a custom alert action, create a search to trigger the action.  Basically, the code needs to be running in order Visual Studio Code to attach.

Finally, start the debugger in Visual Studio Code.  This will attach Visual Studio Code to the running process in Splunk Enterprise and enable a familiar debug experience.

# Splunk Enterprise to Visual Studio Code Connection Methods

Visual Studio Code needs network connectivity to Splunk Enterprise in order to enable debugging.  This connectivity can be done with an IP address and port number, or you can use SSH to connect.  Using SSH for debugging simplifies things when Splunk is running in on a cloud provide while Visual Studio Code is runs on a workstation elsewhere.  In either case, the debug workflow is the same.

[[Debugging with Network Connectivity]] 

