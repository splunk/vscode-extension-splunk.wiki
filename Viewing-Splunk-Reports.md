It is possible to view Splunk visualizations in Visual Studio Code without leaving the code editor.

# Enable Embedding on a Splunk Report
[Report embedding](https://docs.splunk.com/Documentation/Splunk/latest/Report/Embedscheduledreports) enables Splunk visualizations and reports to be used outside of the Splunk Web interface.

* On the Splunk search head, go to `Settings` -> `Searches, reports, and alerts`
* On the report to be embedded, choose `Edit` -> `Embed`
* Click the `Enable Embedding` button.

Note: it is not necessary to use the generated HTML

[[images/enable_embedding.gif]]

# View the Report in Visual Studio Code

* Open the Splunk Explorer from the Activity Bar
* Refresh the reports in the report view
* Click the `View` icon on the report

[[images/embedded_view.gif]]

Note: this view will refresh based on the `View Refresh Interval` in the [settings](https://github.com/splunk/vscode-extension-splunk/wiki/Extension-Settings).
