## Extension Setup

Install the Tracy browser extension with Firefox or Chrome using one of the following links:
* [Firefox](https://addons.mozilla.org/en-US/firefox/addon/tracyplugin/)
* [Chrome](https://chrome.google.com/webstore/detail/tracy/lcgbimfijafcjjijgjoodgpblgmkckhn)

## If you want to run Tracy from an earlier release or a specific commit
Load the extension using the add-on [developer options](https://developer.chrome.com/extensions/getstarted). In order to get the UI working, you will need to build it with `npm run build` from the root directory of the project. Once that is done, you should be able to sideload the extension using the browser development options. When loading an unpacked extension, load the `plugin/manifest.json` file from the commit version you are trying to run tracy from.

## Tracy UI in the Web Application
Tracy will highlight input fields with the Tracy Owl Logo. Note that certain types of form fields will not be highlighted, such as those marked "telephone" or "number". By clicking on the logo, you will have the option to insert any saved Tracy Payloads. Here's an example of what that looks like in the Google Gruyere Profile page:

![Tracy UI in Google Gruyere](https://i.imgur.com/cafv0DR.png)

