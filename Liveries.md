# Livery Tool

The Liveries tab provides functionality to view liveries for Assetto Corsa Competizione. These liveries consist of a json file and a folder where the actual decals and sponsors are located.

## Importing liveries
Supported archives: .rar, .7z and .zip
The importer will scan the archive for the livery json files and according to these files will look for the custom skins folders.

## Exporting liveries
A single livery can be exported by right clicking the livery and clicking "Save Skin as zip archive".
Skin packs can be created by right clicking the Teams or separate Liveries and clicking Add to Skin Pack.

## Generating DDS(DirectDraw Surface) files
The Liveries tool allows you to generate the DDS files which the game uses in the showroom and in the 
When the selected skin contains for example a sponsors.png, but no sponsors_0.dds and sponsors_1.dds, a button will appear in the display panel to generate the files. This might take a while and takes use of your GPU.
