# Dialogue Editor

The Dialogue Editor lets you create and edit dialogue xml files for NPC conversations. To open the Dialogue Editor, select the Tools menu from the top toolbar, and select XML Tools>Dialogue Editor. You can also select a Dialogue file and click "Open in Editor" in the Inspector. This will open a window, similar to the Unity animator window.

There are three types of nodes:
- Entry Nodes (Green): Nodes that can start a conversation. These have an Entry Condition set.
- Normal Nodes (Grey): A typical node.
- Exit Nodes (Red): A node that can exit the conversation

You can click nodes and drag them around for convenience, or click "Reset Node Positions" to put them back. You can pan the canvas by clicking empty space and dragging.

# Creating A New Dialogue File

Click "Create New Tree..." and select a location.

# Importing An Existing Dialogue File

Click "Import..." and select a dialogue XML file. Then, select a location to save your file. 

# Editing Dialogue

Click a node and look in the Inspector.

[How to set up conditions](https://github.com/GameWyrm/outer-wilds-xml-tools/wiki/XML-Editor-Settings#conditions)
[How to set up Ship Logs](https://github.com/GameWyrm/outer-wilds-xml-tools/wiki/Ship-Log-Editor)

- Language: The currently selected language for editing text. See [Languages](https://github.com/GameWyrm/outer-wilds-xml-tools/wiki/Languages) for more.
- Name: The internal name of the node.
- Entry Conditions: List of conditions that must be met for this node to be the node the player starts the conversation with. One and only one node should have the condition DEFAULT.
- Randomize: If ticked, a random group of entries will be presented when this node is hit.
- Entries: Groups of pages that will be shown when this node is hit.
  - Pages: Each page has two text boxes. The top box is the internal translation key of the page, the second box is the actual displayed text in the selected language.
  - If you want to create new pages, you can either click the "New Page (Auto)" button to create an auto-generated page, type text in the "New Page" field to create a new page with given key, or reuse an existing page.
  - The "Add New Entry Set" creates a new set of possible pages this can show, useful if you use the randomize option.
- Reveal Facts: A list of facts that will be revealed when you encounter this node.
- Set Persistent Condition: A persistent condition that will get set when you encounter this node.
- Set Loop Conditions: A list of temporary loop conditions that will get set when you encounter this node.
- Disable Persistent Condition: A persistent condition that will be cancelled (set to 0) when this you encounter this node.
- Dialogue Target Shiplog Conditions: A list of conditions that must be met in order to move to the target.
- Dialogue Target: The node that will be hit after this node is finished. 
- Dialogue Options: A hub of dialogue options that can be selected from this entry. You can create new entries by either clicking the "New Entry (Auto)" button, entering text into the "New Entry" textbox, or selecting an existing entry to reuse.
  - Required Ship Logs: A list of ship log facts that must be discovered for this option to appear.
  - Required Persistent Conditions: A list of persistent conditions that must be true for this option to appear.
  - Cancelled Persistent Conditions: A list of persistent conditions that must be false for this option to appear.
  - Required Loop Condition: A temporary loop condition that must be true for this option to appear.
  - Cancelled Loop Condition: A temporary loop condition that must be false for this option to appear.
  - Text: The text of this option. Top text box is the unique translation key, the bottom text box is the user-facing text of the option in the selected entry.
  - Dialogue Target: The dialogue node that will be hit when this option is selected.
  - Loop Condition To Set: A temporary loop condition that will be set true when this option is selected.
  - Loop Condition To Cancel: A temporary loop condition that will be set false when this option is selected.
  - Delete This Option: Removes this option permanently.
- Delete Node: Removes this node permanently.

To create a brand new node, you can click the "Create New Node" button.

# Exporting

Click the "Export" button and select a location to export the xml to.