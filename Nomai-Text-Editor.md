# Nomai Text Editor

The Nomai Text Editor lets you create and edit dialogue xml files for NPC conversations. To open the Nomai Text Editor, select the Tools menu from the top toolbar, and select XML Tools>Nomai Text Editor. This will open a window.

You can pan the canvas by clicking empty space and dragging.

## Creating A New Nomai Text File

Press "Create New Tree..." and select a location to save the asset to in your project. Then, click "Create New Node" to generate a new node to start with.

## Importing An Existing Nomai Text File

Click "Import..." and select your Nomai Text to import. Then, select a location to save your asset to.

## Editing Nomai Text

Click on a node and look at the inspector. You can create new nodes from the toolbar.

- Language: The currently selected language for text editing
- Parent ID: The parent node of this node.
- Location: Can be A, B, or None. B is only relevant for projector walls. If A or B is selected, the arc will appear as yellow if the location of the projector is the opposite of the arc.
- Text: The text shown when translating the arc. The top textbox is the unique key for the text in the current language, while the bottom textbox is the text the player will see in the currently selected language.

The Ship Log section lets you pick logs that get discovered when translating arcs. You'll need to create a condition set to translate logs.

[How to set up Ship Logs](https://github.com/GameWyrm/outer-wilds-xml-tools/wiki/Ship-Log-Editor)

> [!NOTE]
> Nomai text condition sets are not the same as Loop and Persistent conditions, which are set up in the [XML Editor Settings](https://github.com/GameWyrm/outer-wilds-xml-tools/wiki/XML-Editor-Settings) file.

- Reveal for A/B Source: Only reveal the fact if the projector wall is set to A or B respectively.
- Reveal Fact: The fact that will be revealed when you translate the relevant arcs
- Arcs: A list of arcs that can be translated to reveal this fact

## Exporting

Click "Export" and select a location to export the XML file to.