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

# Debug Walkthrough

## Modifying your code
In order to debug your Python code, some minor changes need to be made. Place the following in your Python file you would like to debug:

    import sys, os
    sys.path.append(os.path.join(os.environ['SPLUNK_HOME'],'etc','apps','SA-VSCode','bin'))
    import splunk_debug as dbg
    dbg.enable_debugging(timeout=25)

The above code does 2 main things:

1. Appends the path of the supporting add-on to the Python path. This makes is possible for your code to import the necessary modules without copying them to your project.
1. Starts the debug server for your code. The timeout parameter specifies how long, in seconds, the debug server will wait for Visual Studio Code to connect to the running process. If a connection is not made during this time period, the Python code will continue to run as normal.

### Setting a break point (optional)
Breakpoints can be set in Visual Studio Code, or you can use the following line to force a breakpoint anywhere in your Python code:

    dbg.set_breakpoint()

### Configure debugging with debug.conf (optional)
The debugger can be configured for an app by creating a new file with the name debug.conf in the `$SPLUNK_HOME/etc/apps/<app_directory>/local/ directory`.

#### debug.conf
    [debug]
    enabled = <boolean>
    * Set whether an app allows debugging
    * Enabling debugging can delay execution and introduce artificial latency.  It is recommended to either remove debug code or disable debugging options for production.
    * Default: true

Important: enabling debugging can delay execution and introduce artificial latency. It is recommended to either remove debug code or disable debugging options for production.

## Starting the Visual Studio Code Debugger
Visual Studio Code attaches to your modified code using a debug configuration created by the supported add-on. This configuration is named "Splunk Enterprise: Python Debugger".

### Step 1 - open your Splunk Enterprise folder in Visual Studio Code
It is necessary to open the folder in order for Visual Studio Code to read the debug configuration created by the supporting add-on.
After launching Visual Studio Code, choose Open folder...

[[images/vscode-open-folder.png]]

### Step 2 – start the debugger
Once your Python code is running, perform the following steps in Visual Studio Code:

1. Select debug from the Visual Studio Code side bar
1. Choose the "Splunk Enterprise: Python Debugger" configuration
1. Click the start debugging button

[[images/vscode-start-debug.png]]