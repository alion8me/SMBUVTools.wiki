Welcome to the SMBUVTools wiki! There are currently three UV editing tools in this add-on. They can all be accessed by going into Edit Mode > UV Mapping (default shortcut key U).

# SMB Checker Cube Projection
This tool will do a cube project for the selected faces with scaling based on the currently active face's texture in order to make them the appropriate size.

![Example of situation for using the SMB Checker Cube Projection tool.](https://i.imgur.com/OWg91ov.png)

This is an example of a selection you might use the SMB Checker Cube Projection tool on.

![Previous example after application of the tool.](https://i.imgur.com/ooAi8FI.png)

This is what the same example looks like after application of the tool.

## Settings
* Checker Size: Size of a single checker square in the checker texture being used. Default value of 64.

# SMB Checker FAQ
This tool does a Follow Active Quads operation followed by a directional rescaling operation to attempt automatic checker alignment.

![Example situation for use of SMB Checker FAQ tool.](https://i.imgur.com/55mI8X7.png)

This is an example of what a selection for use of this tool should look like - just like you would for Blender's default Follow Active Quads, with an active face selected that already has a UV mapping that you want and then a path of faces leading off of it that you want to Follow Active Quads for. This tool only changes the UV mapping of the faces that are selected but NOT the active face.

![Example from before after application of the tool.](https://i.imgur.com/Htw34F4.png)

After applying the tool, your mesh should look something like this.

## Settings
* Odd?: Whether or not to have an odd number of checker squares lengthwise in the selected but not active quads. If this setting is unticked it will attempt to have an even number of checker squares lengthwise instead. Default value of enabled.
* Checker Size: Size of a single checker square in the checker texture being used. Default value of 64.

# SMB Smart FAQ
This tool does a Follow Active Quads operation followed by a scaling operation. It is intended to be useful for texturing edges but can also be used in other ways.

![Example situation for the use of the SMB Smart FAQ tool.](https://i.imgur.com/hzttjGC.png)

This is an example of what a selection for this tool looks like. In this case you still want to have the UV coordinates for your active face set but its scaling in the direction of the follow active quads does not matter since the purpose of this tool is to rescale all of the selected faces to tile a set number of times. 

![Previous example after applying the SMB Smart FAQ tool.](https://i.imgur.com/1WMzuzl.png)

This is what the result of the Smart FAQ tool should look like.

## Settings
* Include Active Face?: Whether or not to include active face in the rescaling operation. If disabled, tool will not function properly if the active face is connected via its edges to more than one selected face. Default value of enabled.
* Number of Tiles: How many times to tile the texture on the selected faces. Default value of 8.00.
* Tiling Axis: Which axis to tile the texture on. Defaults to U Axis.
