Commands can be accessed via the Command palette.  Some commands are also available in the [Splunk view container](https://github.com/splunk/vscode-extension-splunk/wiki/Viewing-Splunk-Reports) in the action bar.

# Opening the Command Palette

### Windows

<kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>P</kbd>

### Mac

<kbd>⌘</kbd> + <kbd>Shift</kbd> + <kbd>P</kbd> (Mac)

# Extension Commands
* `splunk.search.adhoc` - run an ad-hoc search. Results render in Splunk channel in the OUTPUT view tab.
* `splunk.savedSearch.run` - runs a Splunk Enterprise saved search. Results render in Splunk channel in the OUTPUT view tab.
* `splunk.savedSearches.refresh` - requests Saved searches from the configured Splunk Enterprise instance.
* `splunk.new.modviz` - creates scaffolding for a Splunk Enterprise custom visualization.
* `splunk.new.command` - creates scaffolding for a Splunk Enterprise custom search command.

## Running a Saved Search via the Command Palette

### Prerequisites
* Configure the `Splunk Enterprise REST URL` setting in Visual Studio Code.
* Configure the `Token` setting in Visual Studio Code.

For more information, refer the the [extension settings](https://github.com/splunk/vscode-extension-splunk/wiki/Extension-Settings) page.

### Procedure
* Open the command palette
* `Splunk: Run Saved Search` + <kbd>Enter</kbd>
* Choose a saved search from the dropdown menu
* Results will be written to the `OUTPUT` console

[[images/saved_search_palette.gif]]

## Running a Saved Search via the Activity Bar

### Prerequisites
* Configure the `Splunk Enterprise REST URL` setting in Visual Studio Code
* Configure the `Token` setting in Visual Studio Code
* `Enable Splunk Explorer` setting Visual Studio Code is enabled 

For more information, refer the the [extension settings](https://github.com/splunk/vscode-extension-splunk/wiki/Extension-Settings) page.

### Procedure
* Select the Splunk Explorer item in the activity bar
* Expand Saved Searches
* Click the search icon

[[images/saved_search_activity_bar.gif]]