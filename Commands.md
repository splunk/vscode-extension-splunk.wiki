Commands can be accessed via the Command palette.  Some commands are also available in the [Splunk view container](https://github.com/splunk/vscode-extension-splunk/wiki/Viewing-Splunk-Reports) in the action bar.

# Opening the Command Palette

### Windows

<kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>P</kbd>

### Mac

<kbd>⌘</kbd> + <kbd>Shift</kbd> + <kbd>P</kbd> (Mac)

# Extension Commands
* `splunk.search.adhoc` - runs an ad-hoc search. Results render in the Splunk channel in the OUTPUT view tab.
* `splunk.savedSearch.run` - runs a Splunk Enterprise saved search. Results render in the Splunk channel in the OUTPUT view tab.
* `splunk.savedSearches.refresh` - requests saved searches from the configured Splunk Enterprise instance.
* `splunk.new.modviz` - creates scaffolding for a Splunk Enterprise custom visualization.
* `splunk.new.command` - creates scaffolding for a Splunk Enterprise custom search command.

## Running a Saved Search using the Command Palette

### Prerequisites
* Configure the `Splunk Enterprise REST URL` setting in Visual Studio Code.
* Configure the `Token` setting in Visual Studio Code.

For more information, see [Extension Settings](https://github.com/splunk/vscode-extension-splunk/wiki/Extension-Settings).

### Procedure
1. Open the command palette.
1. Enter `Splunk: Run Saved Search`.
1. Choose a saved search from the dropdown menu.
1. Results will be written to the `OUTPUT` console.

[[images/saved_search_palette.gif]]

## Running a Saved Search using the Activity Bar

### Prerequisites
* Configure the `Splunk Enterprise REST URL` setting in Visual Studio Code.
* Configure the `Token` setting in Visual Studio Code.
* Set the `Enable Splunk Explorer` setting in Visual Studio Code to enabled.

For more information, see [Extension Settings](https://github.com/splunk/vscode-extension-splunk/wiki/Extension-Settings).

### Procedure
1. Select the Splunk Explorer item in the activity bar.
1. Expand Saved Searches.
1. Click the search icon.

[[images/saved_search_activity_bar.gif]]