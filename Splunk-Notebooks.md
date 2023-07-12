Splunk Notebooks provide the ability to author SPL Notes, execute SPL Notes as search jobs, and view results.

To get started:
* Configure the following two [Extension Settings](https://github.com/splunk/vscode-extension-splunk/wiki/Extension-Settings):
  * `Splunk Rest Url`
  * `Token` 
* Open any file with the `.splnb` extension.


![SPL Notes](https://github.com/fantavlik/vscode-extension-splunk/assets/4960530/29bc1525-6ee7-464f-8a81-3a56768e74f3)

## Preview: SPL2™ in Enterprise Notebook Support
For those with access to the SPL2™ in Enterprise Preview the [Visual Studio Code Extension for Splunk Enterprise](https://marketplace.visualstudio.com/items?itemName=Splunk.splunk) now provides support for SPL2™ Notebooks.

SPL2™ notebooks are recognized using either of these filename conventions:
* Any file with the `.spl2nb` extension
* A filename matching `modules.json`

### Setup Extension for SPL2™ Deployment
- Visit the Extension Settings for the Splunk Extension for VSCode:


<img width="486" alt="image" src="https://github.com/fantavlik/vscode-extension-splunk/assets/4960530/bbf78a18-8228-49b5-995e-679a442f0b65">

- Enter the REST Url corresponding to your SPL2™ supported deployment with port 8089, example: `https://example.splunkcloud.com:8089`
- Create a Splunk token for the Extension to connect to the deployment via REST, login to your deployment and visit **Settings > Tokens...** or directly visit `https://<STACK_HOST>/en-US/manager/launcher/authorization/tokens`:


<img width="675" alt="image" src="https://github.com/fantavlik/vscode-extension-splunk/assets/4960530/5ff4bc2c-e029-4329-9368-9ece39847fb2">

- Create a "New Token" after Enabling Token Authentication and give an audience (for example "vscode") and copy that token into VSCode Settings under Splunk > Commands: Token


<img width="685" alt="image" src="https://github.com/fantavlik/vscode-extension-splunk/assets/4960530/da456676-59d6-4f89-8f9b-0157453046d9">


**NOTE**: The token value can only be read when it is first created so keep this value in case you need it again, you will copy it from this screen after it has been created: 


<img width="411" alt="image" src="https://github.com/fantavlik/vscode-extension-splunk/assets/4960530/2727e529-60db-4c67-b824-baaf4442a86e">

### Open SPL2™ compatible file
The SPL2™ features of the VSCode Extension are activated when either of the following file types are opened within VSCode: any modules.json file or any file with the .spl2nb extension.
1. Open a blank file in VSCode matching modules.json or *.spl2nb
2. You should see a Notebook style editor similar to below, click + Code to add an SPL2™ Code Cell:

<img width="682" alt="image" src="https://github.com/fantavlik/vscode-extension-splunk/assets/4960530/9e6fe9cf-df2e-4bc0-91ba-bb778ba0873b">


3. Enter your SPL2™ statements. The SPL2™ language server provides autocomplete, code actions (suggesting conversions from SPL1 -> SPL2™ for example), hover documentation of certain commands, and syntax error highlighting. Note: only the last statement will be executed ($q2 in the example below) 

<img width="681" alt="image" src="https://github.com/fantavlik/vscode-extension-splunk/assets/4960530/807dbbc5-a246-4607-a52f-32331814eaac">


4. To run the SPL2™ cell click the play button "Execute Cell", this will send a request to the /spl2-module-dispatch endpoint on your deployment and you can see a search id created (1688147011.543 in the example below): **NOTE**: you may need to widen your VSCode window to see the Job ID


<img width="682" alt="image" src="https://github.com/fantavlik/vscode-extension-splunk/assets/4960530/dfe27884-5804-4a98-9fa6-103ba182bdcf">


5. The results will then be displayed below the cell:

<img width="680" alt="image" src="https://github.com/fantavlik/vscode-extension-splunk/assets/4960530/73a9886e-c0f6-469a-9d5c-475092c87139">


6. Pressing the **Execute Cell** button (or Ctrl + Enter) will run your SPL2™ module for the given cell against the /services/search/spl2-module-dispatch endpoint using the Splunk > Commands: Splunk Rest Url and Splunk > Commands: Token that you set up in [Setup Extension for SPL2™ Deployment](#setup-extension-for-spl2-deployment) above.

7. You can also configure the earliest and latest time window to run the search against by clicking the icons to the lower right of the cell. Valid values include relative times such as `@d`, `-24h`, `-2d@d+2h`, `now` and also Epoch seconds such as `1687909025`:

<img width="682" alt="image" src="https://github.com/fantavlik/vscode-extension-splunk/assets/4960530/aaafd5ac-38f6-410d-94b7-f1890994cb7c">
