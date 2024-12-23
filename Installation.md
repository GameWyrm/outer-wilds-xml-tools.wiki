# Prerequisites

- A Unity project using Unity 2019.4
- [Newtonsoft](https://www.newtonsoft.com/json)

If you're using the [Unity Assets](https://github.com/ow-mods/outer-wilds-unity-wiki/wiki) project, both of these prerequisites should already be fulfilled.

# Installation

> [!WARNING]
> THIS PACKAGE IS IN ALPHA. Your Unity project should be in a git repo, and you should create a new branch before importing this package and your existing mod files.
1. Download the [latest release](https://github.com/GameWyrm/outer-wilds-xml-tools/releases/latest).
2. Open your Unity project. Navigate to your root Assets folder, right-click the project window, and select "Import Package>Custom Package...".
3. Pick the Unity Package you downloaded in step 1. A window should appear with assets to add to your project. You should be fine with the defaults. A new folder called "XML Tools" should be created in the root with all the assets from this package.

# Updating

1. Download the new release that you are updating to.
2. Import the package into your Assets root.
3. The import window will appear. Unless otherwise specified, you should only have the Code folder and Editor References file ticked, then click Import.

# Configuration (Optional)

First, find the file XML Tools/XML User Settings (the purple cog). Commit it as empty to your repo, then add it to your gitignore as this contains information for your install specifically. Then, select it in Unity and change the following:

- Mod Path: The root folder of your mod's local repo (not the Unity project)
- Icons Path: Where your ship log icons are stored
- Vanilla Icons Path: Currently unused. If you have an Outer Wilds rip, this should point to where the vanilla ship log icons are stored as that is where they will be pulled from when vanilla ship logs are supported.
- Ship Log Font: Set to Space Mono copied from an Outer Wilds rip to have a more accurate Ship Log editor

Now that you have everything set up, you can start working with the editors. Check the appropriate page for the tool you want to use to get started using it.