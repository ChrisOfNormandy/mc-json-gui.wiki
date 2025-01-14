# How to Use

The home page is currently blank.
This will change later as features are added.

## Create a New Workspace

Navigate to the `/mods` page using the link under the heading.

This is where all mod content management is hosted.

To create your first mod namespace / workspace, provide your mod (or namespace) name in the input under "New Mod."
Next, click the "Create" button.

You will be redirected to your new mod content page under `/mods/NAMESPACE`.

## Basic Features

Once you have a mod / namespace and are viewing its workspace, you have the following features and options available:

1. The ability to create multiple workspaces, navigated with the "Mods" ribbon
2. Importing and exporting the current workspace as a ZIP archive (**does not build your Minecraft content**)
3. A list of block definitions
4. A list of item definitions
5. "Get Content" to generate your Minecraft resources as a ZIP archive in an appropriate folder structure for mods
6. The ability to delete the current workspace

## Defining Content

Blocks and items are displayed as lists of basic content definitions.
To create, provide a block or item name in the respective "Name" input and select a content type from the respective selection.

For example, blocks can be cubes (a standard block), pillars (logs), slabs, stairs, pressure plates, buttons, fences, walls, and more.

Next, click the "New Block" or "New Item" button to create the definition.

Each content listing has:

- A form for supplying textures
- A form for renaming the listing
- A button to download each JSON individually
- A button to delete the listing

Some listings have special features depending on their type, such as cubes and pillars providing buttons for "Create Wood Set" and "Create Stone Set."
"Sets" are collections of blocks or items that relate to the "parent" content.
For example, if you're defining a stone block, clicking "Create Stone Set" will create listings for a pressure plate, button, slab, stairs, and wall.
Likewise, the wood set will create wood related block items.

:point_right: Block names should not include suffixes like `_stairs` or `_wall`.
This app will append the appropriate suffixes as needed according to the block / item type.

Content lists will display each item **by name, alphabetically**.
For example, having definitions for blocks "andesite," "basalt," and "chalk" will be separated into their own portions.
Creating a stone set for each will conjoin all the listings under the appropriate title.
Each listing's name will be identical; **this is expected and appropriate**.

Duplicates - listings with the same name and type - will display a "DUPLICATE" warning, but won't be ignored.

## Exporting Finished Resources

In a workspace, click the "Get Content" button to generate a ZIP archive with your resources.
The folder structure within is configured for mod development, but should work for resource and data packs with minor, if any, alterations.