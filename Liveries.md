# Livery Tool

The Liveries tab provides functionality to view liveries for Assetto Corsa Competizione. These liveries consist of a json file and a folder where the actual decals and sponsors are located.

## Browsing liveries
By right clicking a livery, options appear to open the json file of the livery and the custom skin directory of that livery. This should give you easy access to the correct folder when for example creating a livery and you want to open up the files inside.
You can also Delete the livery files, this is permanent so be warned!

## Importing liveries
Supported archives: .rar, .7z and .zip.
The importer will scan the archive for the livery json files and according to these files will look for the custom skins folders.

Once a list appears of succesfully imported liveries you can set a tag for liveries by highlighting them.

## Exporting liveries
A single livery can be exported by right clicking the livery and clicking "Save Skin as zip archive".
Skin packs can be created by right clicking the Teams or separate Liveries and clicking Add to Skin Pack.

## Tagging Liveries
Liveries once imported can be tagged with a so called Tag. Tags can also be exported by right clicking them.

## Generating DDS(DirectDraw Surface) files
The Liveries tool allows you to generate the DDS files which the game uses in the showroom and in the races.
There is a button to generate them in bulk or when the selected skin contains for example a sponsors.png, but no sponsors_0.dds and sponsors_1.dds, a button will appear in the display panel to generate the files. This might take a while and takes use of your GPU.
