# Ship Log Editor

To open the Ship Log Editor, select the Tools menu from the top toolbar, and select XML Tools>Ship Log Editor. This will open a window.

> [!TIP]
> If you want entries to have their photos, you'll need to set an icons path in the [XML User Settings](https://github.com/GameWyrm/outer-wilds-xml-tools/wiki/XML-Editor-Settings). You can also set a font for the entry titles in that file as well.

> [!NOTE]
> Vanilla ship logs, conditions, and entries are not currently supported.

## Controls

Click empty space and drag to pan the canvas. Use the scroll wheel or the - and + buttons in the toolbar to zoom. Click empty space to deselect any entries.

## Creating A New Ship Log File

Select "Create New File" from the toolbar. This will open a small window with three text fields and a button:

1. Planet Name: The unique internal name that will be used for the planet the ship log entries are tied to. This does not need to match the display name.
2. Default Entry ID: Creating a new ship log file will also give you a new default entry. Specify the ID of the entry.
3. Default Entry Name: Specify the name of the entry.

A new entry should appear in the top left of the Ship Log editor window (if not, click the "Reset Camera" button).

## Importing An Existing Ship Log File

Click the Import button in the toolbar, and select your ship log XML file. Then, select your System JSON. Finally, select a location to save your new ship log file.

## Creating A New Entry

Click the "Create New Entry..." button. A window will appear. The first drop-down is the planet you want to create the entry for. Then, you'll want to set an ID and name, and optionally the curiosity.

## Editing Entries

Click an entry to highlight it in the Inspector.

[How to set up conditions](https://github.com/GameWyrm/outer-wilds-xml-tools/wiki/XML-Editor-Settings#conditions)

- Curiosities: Shows all currently registered curiosities, and their default and highlighted colors. To register new Curiosities, select an entry that you want to make a curiosity and tick the "Is Curiosity" checkbox below.
- Parent entry: If this entry has a parent, you can select it from here.
- Position: The location the entry is in the Ship Log. If the entry is a child entry, you can also set its position relative to its parent.
- Language: The currently selected language for editing entries. You can select any currently registered [language](https://github.com/GameWyrm/outer-wilds-xml-tools/wiki/Languages).
- Entry Name: The name of the entry. The top field is the internal name, while the bottom field is the display name (translated).
- Curiosity: The curiosity this entry belongs to. Determines the color of the entry.
- Is Curiosity: Makes this entry a curiosity and registers a new Curiosity for the planet.
- Ignore More To Explore: Whether this entry will have "There's more to explore here" text and the orange asterisk if facts have not been discovered for this entry.
- Parent Ignore Not Revealed: When the parent of this entry is determining whether its "More To Explore" text should appear, this child entry will be ignored.
- Ignore More To Explore Condition: Select a Persistent Condition which will prevent the "More To Explore" text from appearing.
- Alternate Photo Condition: A condition that will make the entry use a separate icon with the suffix "_alt".
- Rumor Facts: A list of Rumor Facts tied to this entry (the arrows connecting entries). You can create a new Rumor Fact by either entering text into the "Create new fact with custom ID" field, or pressing "Create new fact with automatic ID". For various reasons (primarily laziness) you cannot change the ID of a fact after you create it (though, since they're internal only, you shouldn't need to anyway).
  - Source ID: The Entry that is pointing to this entry via this rumor.
  - Rumor Name: Fill these in if you want the entry to change its name when you've discovered this rumor, but not any explore facts for the entry. The top box is the internal name of the rumor, and the bottom box is the display name.
  - Rumor Name Priority: If there are multiple rumors with Rumor Names, the rumor with the highest priority will set the entry's name.
  - Ignore More To Explore: Whether this rumor should make the "More To Explore" text appear when not discovered.
  - Text: The text of the rumor when the entry is selected. Top field is the internal key, bottom field is the displayed text.
- Explore Facts: A list of Explore Facts tied to this entry. You can create a new Explore Fact by either entering text into the "Create new fact with custom ID" field, or pressing "Create new fact with automatic ID". For the same reasons as Rumor Facts, you cannot change the ID of a fact after you create it.
  - Ignore More To Explore: Whether this fact should make the "More To Explore" text appear when not discovered.
  - Text: The text of the fact when the entry is selected. Top field is the internal key, bottom field is the displayed text.
- Child Entries: List of all child entries. You can make another entry a child of this entry, but only if it belongs to the same planet file and is not itself a child.
- DELETE THIS ENTRY: Deletes the selected entry permanently.

## Exporting

Select the Ship Log file that you created in either the Creating A New Ship Log File or Importing An Existing Ship Log file step. You can either find it manually or click the "Select Asset" button while no entries are selected in the Ship Log Editor.

To export the XML, simply click the "Export XML" button in the Inspector and select a location. 

For JSON, there are a few different things. Entry Positions can be parsed from the same Ship Log File. Copy the relevant entry positions and paste them into your system file. For Curiosities, click empty space in the Ship Log Editor and click the button to parse Curiosity data. Copy that JSON into your system file.

> [!NOTE]
> **Why can't I just export the JSON directly like I can XML?**
> The XML Tools suite is not a full replacement for New Horizons editing and doesn't support most features of New Horizons files. It's expected that you'll be doing a lot of editing outside of XML Tools, and requiring keeping them in sync with Unity constantly would be very cumbersome. 