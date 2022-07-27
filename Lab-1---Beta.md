# 1. Set up Development environment

Before setting up the dev environment, please download the binaries and install them as mentioned in the Pre-requisites section and then proceed ahead

## 1.1 Pre-requisites

For this lab, you will require knowledge to build application using react and the following software to set up a development environment.

1. [Java 11](https://www.oracle.com/in/java/technologies/javase/jdk11-archive-downloads.html). Once installed ensure the `java` command works on the command line and `JAVA_HOME` environment variable is set in your system.
2. [Maven 3.5.X or later](https://maven.apache.org/download.cgi). [Installation Instructions](https://maven.apache.org/install.html)
3. [Node v16.X.X](https://nodejs.org/en/)
4. IDE - We will be using Visual Studio Code. If you are using [Visual Studio Code](https://code.visualstudio.com/download), download the [Adaptive Form Builder Extension](https://experienceleague.adobe.com/docs/experience-manager-headless-adaptive-forms/assets/adaptive-form-builder-0.11.0.vsix?lang=en) as well. To install the extension follow the steps as per the [official Microsoft documentation](https://code.visualstudio.com/docs/editor/extension-marketplace#_install-from-a-vsix)
5. [AEM Cloud SDK AEM SDK v2022.7.8005.20220711T194049Z-220600](https://experience.adobe.com/#/downloads/content/software-distribution/en/aemcloud.html?package=/content/software-distribution/en/details.html/content/dam/aemcloud/public/aem-sdk-2022.7.8005.20220711T194049Z-220600.zip)
6. [AEM Forms add-on v2022.07.06.02-220600](https://experience.adobe.com/#/downloads/content/software-distribution/en/aemcloud.html?package=/content/software-distribution/en/details.html/content/dam/aemcloud/public/aem-forms-addon-2022.07.06.02-220600.zip)

To download the supported version of Adobe Experience Manager as a Cloud Service SDK and AEM Forms add-on, Your Adobe Organization must be provisioned for AEM as a Cloud Service to download the AEM as a Cloud Service SDK

Before moving ahead ensure `java`, `mvn`, `node`, `npm` are configured in your path and are working on the command line.

## 1.2 Start Local AEM Author Instance

Follow the instructions mentioned in the section [Set up a local development environment and initial development project](https://experienceleague.adobe.com/docs/experience-manager-headless-adaptive-forms/using/setup-development-environment.html?lang=en)

> 1. Download and extract the Adobe Experience Manager as a Cloud Service SDK
> 2. [Set up an Author instance](https://experienceleague.adobe.com/docs/experience-manager-learn/cloud-service/local-development-environment-set-up/aem-runtime.html?lang=en#set-up-local-aem-author-service). When launching the SDK Quickstart, include the argument `-r prerelease`. All headless specific features are behind pre-release (Publish instance is not necessary for this lab session)
> 3. Access the local [AEM Author](http://localhost:4502) instance, and access Help > “About Adobe Experience Manager” to validate the versions. Adobe Experience Manager version should be greater than or equal to: 2022.7.8005.xxx (with a suffix – PRERELEASE), and Adobe Experience Manager Forms version greater than or equal to: 2022.07.06.02.xxx.


## 1.3 Generate the sample archetype project

- Open the command prompt and run the below command to create an Experience Manager Forms as a Cloud Service project. Use archetypeVersion 37 or later

```
mvn -B org.apache.maven.plugins:maven-archetype-plugin:3.2.1:generate \
-D archetypeGroupId=com.adobe.aem \
-D archetypeArtifactId=aem-project-archetype \
-D archetypeVersion=37 \
-D appTitle=myheadlessform \
-D appId=myheadlessform \
-D groupId=com.myheadlessform \
-D includeFormsheadless="y"
```

- The archetype project comes with the auto-public repository configured. To setup the repository in your Maven settings, refer to
```
https://experienceleague.adobe.com/docs/experience-cloud-kcs/kbarticles/KA-17454.html?lang=en
```

## 1.4 Build/Deploy the archetype project to create first headless adaptive form

- Open Command line and navigate to the directory of your headlessform project created in the archetype
- Building the project will take some time since it requires downloading multiple dependencies from different repositories.
```
mvn clean install
```
- You can optionally deploy the project beforehand to your local aem instance to save time during the lab. To deploy to your local development environment, use the following command:
```
mvn -PautoInstallPackage clean install
```

- Once the above command is successfully run, you should see the following output on your console,

```
[INFO] Reactor Summary for myheadlessform 1.0.0-SNAPSHOT:
[INFO]
[INFO] myheadlessform ..................................... SUCCESS [  0.233 s]
[INFO] myheadlessform - Core .............................. SUCCESS [  6.830 s]
[INFO] myheadlessform - UI Frontend ....................... SUCCESS [  7.885 s]
[INFO] myheadlessform - UI Frontend Forms ................. SUCCESS [01:26 min]
[INFO] myheadlessform - Repository Structure Package ...... SUCCESS [  1.172 s]
[INFO] myheadlessform - UI apps ........................... SUCCESS [  5.478 s]
[INFO] myheadlessform - UI content ........................ SUCCESS [  2.845 s]
[INFO] myheadlessform - UI config ......................... SUCCESS [  0.637 s]
[INFO] myheadlessform - All ............................... SUCCESS [ 22.136 s]
[INFO] myheadlessform - Integration Tests ................. SUCCESS [  9.759 s]
[INFO] myheadlessform - Dispatcher ........................ SUCCESS [  0.075 s]
[INFO] myheadlessform - UI Tests .......................... SUCCESS [  0.080 s]
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time:  02:24 min
```
- The local author instance should now show a template `Blank with Core Components` during Adaptive Form creation.

# 2. Create your first headless adaptive form

## 2.1 Create a Headless Adaptive Form inside AEM

* Open your browser and enter the URL of the author instance. If you started the author instance with defaults as mentioned in the official docs, it should be `http://localhost:4502/` 
* After you are logged in, in the upper-left corner, tap **Adobe Experience Manager** > **Forms** > **Forms & Documents**. Tap Create and select Adaptive Form. 
** Select the `Blank with Core Components` template, 
** give a name to your form, for example, `Contact` and tap Create.

* The form opens for editing and displays the contents available in the template. Tap the Adaptive Forms Container component and Tap Properties. In the properties explorer, specify path of the Form Model Definition (`/content/dam/myheadlessform/af_model_sample.json`) uploaded as part of archetype project for the Forms Runtime Document Path option. The container component displays a rendition of the form

* Please make sure that the form is rendered in content frame of forms editor on changing the `form runtime document path (form json)` from Adaptive Forms container component.

> If form does not render on content frame, AEM Cloud service SDK was not started including the argument `-r prerelease`

# 3. Form rendering during local development

- To render the form, hosted on your local development machine. Open the `[Archetype project]/ui.frontend.react.forms.af/.env` file and set the path of form. For example, `/content/forms/af/contact`. Open the command prompt and navigate to the `ui.frontend.react.forms.af` project and run the following command:
```
npm run start
```

- The reason for adding form path to `.env` file is because the form json is [fetched from AEM](https://opensource.adobe.com/aem-forms-af-runtime/api/#tag/Get-Form-Definition). The `npm run start` command internally creates a proxy (ie) it routes all `/adobe` request to AEM server. You can also re-verify the same by opening the dev tools on your browser and checking the network tab.

- Since the call is made to an AEM author instance to fetch the form model definition, please login to the AEM server on separate tab so that the fetch call is authenticated. This would not be required if an AEM publish instance is set-up. In case, the local AEM server is running on a url different than `http://localhost:4502`, the same needs to be updated [here](https://github.com/adobe/aem-forms-af-runtime/blob/gh-pages/lab1/ui.frontend.react.forms.af/webpack.dev.js#L24) for local development.

- Once the above command is run, wait for the following message `webpack compiled with 4 warnings`. This means that the local development server has started successfully.

# 4. Authoring form json using VS Code Plugin

- Open the `[Archetype project]/ui.content/src/main/content/jcr_root/content/dam/myheadlessform/af_model_sample.json/jcr_content/renditions/original` file in Visual Studio Code. This file is the same form model definition which we had uploaded in previous steps

- To use the Adaptive Form Visual Studio Code Plugin, form json file needs to have a suffix of `form.json`, let's rename the original file to `original.form.json` to leverage the IntelliSense. Let's add a new field called `Date of Birth` after `phone` field in the form json (as shown below). Please type each key/value pair in the json to check the IntelliSense feature of VS code plugin.

```
    {
      "name": "dateofbirth",
      "fieldType": "date-input",
      "description": "Date of birth",
      "screenReaderText": "Enter your date of birth",
      "format": "date",
      "type": "string",
      "constraintMessages": {
        "pattern": "Please enter a valid date"
      },
      "label": {
        "value": "Date of Birth"
      },
      ":type": "custom:dateField"
    },
``` 

# 5.  Front-end module customisation

- The `:type` field above represents custom component. Let's change the `[Archetype project]\ui.frontend.react.forms.af` module to include this new component

- Let's use the date picker component from material UI. To use this component, run the following command inside `[Archetype project]/ui.frontend.react.forms.af` module,
```
npm install @date-io/date-fns@latest @date-io/moment@1.1.0 @material-ui/core@latest date-fns@next material-ui-pickers@latest moment@2.24.0 --force
```

- Create a folder called `material-ui` inside src. Add files [Date.tsx](https://github.com/adobe/aem-forms-af-runtime/blob/gh-pages/lab1/ui.frontend.react.forms.af/src/material-ui/Date.tsx) and [mappings.ts](https://github.com/adobe/aem-forms-af-runtime/blob/gh-pages/lab1/ui.frontend.react.forms.af/src/material-ui/mappings.ts). Date.tsx would contain code to render date component with material ui and `mappings.ts` contains mappings to map the `:type` property value with the react component class

- Let's update the adaptive form renderer to use these mappings. Navigate to `[Archetype project]/ui.frontend.react.forms.af/src/Form.tsx` and import the mappings object (ie) replace the following line,
```
import {mappings} from "@aemforms/af-react-components";
```
with
```
import mappings from "./material-ui/mappings";
```

- To see these changes in action on local development server, let's first upload the form model definition with the new changes in AEM as a dam asset. After you are logged in, in the upper-left corner, tap Adobe Experience Manager > Assets > Files. Tap Create and select Files. Upload the file `original.form.json` as DAM asset

- After the upload is complete. Navigate to Adobe Experience Manager > Forms > Forms & Documents and open the `contact` form in editor. Tap the Adaptive Forms Container component and Tap Properties. In the properties explorer, select the `original.form.json` dam asset path for the Forms Runtime Document Path option. The container component displays a rendition of the form 

- Rendition of the form would have the following text since we have still not deployed the customization changes to AEM

```
Undefined Element
{
  "index": 6,
  "name": "dateofbirth",
  "fieldType": "date-input",
  "description": "Please enter your date of birth",
  "screenReaderText": "Enter your date of birth",
  "format": "date",
  "type": "string",
  "constraintMessages": {
    "pattern": "Please enter a valid date"
  },
  "label": {
    "value": "Date of Birth"
  },
  ":type": "custom:dateField",
  "id": "PqTAb51qDOz"
}
```

- Before deploying the changes to AEM, let's validate the customisation changes on local development server by navigating to the `ui.frontend.react.forms.af` project and running the following command:
```
npm run start
```

- Once the above command is run, wait for the following message `webpack compiled with 4 warnings`. This means that the local development server has started successfully.


- Rename the `original.form.json` file back to `original` in the archetype project to avoid `filevault-package-maven-plugin` errors.

- Let's deploy the changes to AEM using the following command

```
mvn -PautoInstallPackage clean install
```

- Once the above command is successfully run, you should see the following output on your console,

```
[INFO] Reactor Summary for myheadlessform 1.0.0-SNAPSHOT:
[INFO]
[INFO] myheadlessform ..................................... SUCCESS [  0.233 s]
[INFO] myheadlessform - Core .............................. SUCCESS [  6.830 s]
[INFO] myheadlessform - UI Frontend ....................... SUCCESS [  7.885 s]
[INFO] myheadlessform - UI Frontend Forms ................. SUCCESS [01:26 min]
[INFO] myheadlessform - Repository Structure Package ...... SUCCESS [  1.172 s]
[INFO] myheadlessform - UI apps ........................... SUCCESS [  5.478 s]
[INFO] myheadlessform - UI content ........................ SUCCESS [  2.845 s]
[INFO] myheadlessform - UI config ......................... SUCCESS [  0.637 s]
[INFO] myheadlessform - All ............................... SUCCESS [ 22.136 s]
[INFO] myheadlessform - Integration Tests ................. SUCCESS [  9.759 s]
[INFO] myheadlessform - Dispatcher ........................ SUCCESS [  0.075 s]
[INFO] myheadlessform - UI Tests .......................... SUCCESS [  0.080 s]
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time:  02:24 min
```

# 6. Verify Submission

- Open the `contact` form which was created earlier in form editor. Tap the Adaptive Forms Container component and Tap Properties. In the properties explorer, under `submission` select `submit action` as `Submit to rest end point` and check the `enable post request` checkbox. To input a value for `URL for post request`, go to `https://requestbin.com/` and click on `create a public bin`, this would create a public HTTP end point in the following format (for example) https://enphg7yiuy00c.x.pipedream.net. Input this value in the `URL for post request field` and save the Properties dialog.

- Navigate to the form on preview mode in AEM or on local development server, and on submit you should see the data on the public end point. API definition for submit end point can be checked [here](https://opensource.adobe.com/aem-forms-af-runtime/api/#operation/submitForm)

> If submission does not work, the step 2 mentioned [here](#5.-Front-end-module-customisation) did not execute successfully