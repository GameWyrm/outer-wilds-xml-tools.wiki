# Language Files

You can create language files and easily switch between and edit them. An English file is created for you by default and is set as the Default Language.

## Creating A New Language File

Select the [XML Editor Settings](https://github.com/GameWyrm/outer-wilds-xml-tools/wiki/XML-Editor-Settings) file and expand the "Supported Languages" foldout in the Inspector. From the "Create new language" drop-down, select the language you want to add. The available languages are natively supported by Outer Wilds, but if you have a custom language you want to support with [Interplanetary Polyglot](https://outerwildsmods.com/mods/interplanetarypolyglot/) you can pick "Custom". You can then add your custom language with the "Custom Language File Name" field. Once you have your language selected, click the "Create New Language Asset" button, and you should see it under the Supported Languages list at the top of the foldout. New languages are saved to the root XML Tools folder.

## Importing Or Appending An Existing Language File

After your language file has been created, select the XML Editor Settings and find it in the Supported Languages foldout. Click the "Import And Append JSON" button, then navigate to your relevant translation file. If your language file already contains info from translation file, you'll be asked if you want to update the language.

## Exporting

Either select the language you want to export manually or click "Select Asset" from the XML Editor Settings. Click "Parse Data", which will generate a textbox with all the information the language file is storing. You can choose to either click the Copy To Clipboard button or select the text you want to export manually. Open your translation file, and paste the data you want to export into the file, overwriting keys that already exist.

> [!NOTE]
> **Why can't I just export the JSON directly like I can XML?**
> The XML Tools suite is not a full replacement for New Horizons editing and doesn't support most features of New Horizons files. It's expected that you'll be doing a lot of editing outside of XML Tools, and requiring keeping them in sync with Unity constantly would be very cumbersome. 