# 1. Set up Development environment

For this session, please setup development environment as mentioned in the [last session](https://github.com/adobe/aem-forms-af-runtime/wiki/Lab-1---Beta#1-set-up-development-environment). It is expected that you have completed lab 1 before this lab session. Additionally, one would have to install the following artifacts to use the new features like localization, forms web sdk improvements etc

- Navigate to the `ui.frontend.forms.af` module inside the project created during last lab session and update the forms web sdk to the latest version (ie) `0.22.4`. An example can be seen [here](https://github.com/adobe/aem-forms-af-runtime/blob/lab2/ui.frontend.react.forms.af/package.json#L38-L40) and re-build the project after updating the dependencies.

- Install the latest [visual code extension](https://experienceleague.adobe.com/docs/experience-manager-headless-adaptive-forms/assets/adaptive-form-builder-0.12.0.vsix?lang=en) which is **required** to localise adaptive form definition. To use the new version, uninstall the previous version and install the latest one. More details can be found [here](https://experienceleague.adobe.com/docs/experience-manager-headless-adaptive-forms/using/visual-studio-code-extension-for-headless-adaptive-forms.html)

- To fetch the form model definition from local development server without using AEM, we would need to update the environment variables and web pack configuration. Let's first install web pack plugin and react router related dependencies (for localisation) using the following command,
```
npm install --save-dev copy-webpack-plugin --save react-router-dom react-router
```

- Copy and paste the file contents from [`webpack.common.js`](https://github.com/adobe/aem-forms-af-runtime/blob/lab2/ui.frontend.react.forms.af/webpack.common.js), [`webpack.dev.js`](https://github.com/adobe/aem-forms-af-runtime/blob/lab2/ui.frontend.react.forms.af/webpack.dev.js), [`.env`](https://github.com/adobe/aem-forms-af-runtime/blob/lab2/ui.frontend.react.forms.af/.env), [`.env.development`](https://github.com/adobe/aem-forms-af-runtime/blob/lab2/ui.frontend.react.forms.af/.env.development) in `ui.frontend.react.forms.af` module . Also, copy the file [`Form.tsx`](https://github.com/adobe/aem-forms-af-runtime/blob/lab2/ui.frontend.react.forms.af/src/Form.tsx) and [`FormWithLanguageRoute.tsx` ](https://github.com/adobe/aem-forms-af-runtime/blob/lab2/ui.frontend.react.forms.af/src/FormWithLanguageRoute.tsx) and paste it inside `src` folder of `ui.frontend.react` 

# 2. Creation of a multi-step form

- Download the multistep.form.json from [here](https://github.com/adobe/aem-forms-af-runtime/blob/gh-pages/lab2/ui.frontend.react.forms.af/examples/multistep.form.json). Let's first upload the form model definition downloaded into AEM as a dam asset. After you are logged in, in the upper-left corner, tap Adobe Experience Manager > Assets > Files. Tap Create and select Files. Upload the file `multistep.form.json` as DAM asset

- After the upload is complete. Navigate to Adobe Experience Manager > Forms > Forms & Documents and open the contact form in editor. Tap the Adaptive Forms Container component and Tap Properties. In the properties explorer, select the `multistep.form.json` dam asset path for the Forms Runtime Document Path option. The container component displays a rendition of the form.

- Let's download the form model definition of this adaptive form to local file system. Let's use the [list forms API](https://opensource.adobe.com/aem-forms-af-runtime/api/#tag/List-Forms) to get the id of this form. For example, in this case, search for the form `/content/forms/af/contact` in the output of the API and based on the `id`, use the [fetch form API](https://opensource.adobe.com/aem-forms-af-runtime/api/#tag/Get-Form-Definition) to get the form mode definition. Right click, click on `Save As`, rename the extension to `.form.json` and save it inside `public` folder of `ui.frontend.react.forms.af` module. Please remove the additional fields `afModelDefinition`, `dataSchema` and `submissionTypes` from the json so that it aligns to the `adaptive form v2` schema.

- Preview the form in local development server using the following command,
```
npm run start
```


# 3. Localisation of a multi-step form

- Open the form model definition saved earlier (ie) `public/L2NvbnRlbnQvZm9ybXMvYWYvY29udGFjdA==.form.json` in VS Code, you should see a `FORM TREE` menu in the explorer. On the right of `FORM TREE`, you should see an icon to translate form definition. Please click this icon to harvest localisable keys and dictionary creation.
``` 
One would need to still make use of machine/human translation to actually translate the string as per language.
```

- You should see `afs:translationIds` key under properties for all form objects which contains localisable keys. 

- To preview the form in a particular locale, we have made use of `react-router`. With the help of this library, we could pass language in the URL path. 

- Let's import the dictionary created in the last step in the front end module as seen [here](https://github.com/adobe/aem-forms-af-runtime/blob/lab2/ui.frontend.react.forms.af/src/Form.tsx#L11) 

- Preview the form on your local development server by navigating to `ui.frontend.react.forms.af` module and using the following command
```
npm run start
```

- Change the translation for the string `Identify Yourself` in the `de-DE` language by navigating to `generated/__localization__` folder. For now, let's change it to `Identify Yourself de`

- Open the form in local development server by navigating to `localhost:3000/de-DE` and you should see the above string translated. The dictionary is fetched from the local development server, you can check the `network tab` in browser dev tools.



