# Introduction

The following steps describe how to make a tower based on an existing tower from the original game. You may also use these steps to create a new custom tower.

# Define tower properties

1. See tower properties on this website: https://interactive.youtd.best/towers/
2. When you've found your tower, open it's family by clicking on the "Family ID" number. This will show all of the towers in the family.
3. Open tower_properties.csv in a spreadsheet editor.
4. When opening the file, a dialog with options should come up. Select "Comma" as a separator and accept the dialog.
5. Add a new row below the first row, the one that contains column names.
6. Fill in properties.
7. Note that everything related to specials, spells and other effects is defined in scripts, not the csv file.
8. The first column called "class name" should contain the name that will be used for the tower class, files and assets in the game. The following rule is used to define a class name: use the name of the lowest tier in the tower family + tier number, without spaces. For example, "Tiny Shrub"="TinyShrub1", "Shrub"="TinyShrub2", "Greater Shrub"="TinyShrub3" and so on.
9. Repeat for other towers in the family.

# Create tower files

1. Right click on `Tower.tscn` in file panel in godot editor.
2. Select "New Inherited Scene", a new scene inheriting from `Tower.tscn` will be created.
3. Save the scene (Ctrl+S).
4. Scene name should match the one that's defined in the csv file.
5. Save in `Scenes/Towers/Instances` folder.
6. Repeat for other tiers of the tower family.
7. Right click on `Scenes/Towers/Instances` and select "New Script...".
8. Enter "Tower" in the "Inherits:" field.
8. Script name should be the same as the scene name for the first tier.

The scene(.tscn) file is used to setup the visuals of the tower. Here you can add sprites to define how the tower will look.
The script(.gd) file is used to define tower spells and effects. Note that the script file is attached automatically to all scene tiers.
Only one script is created per tower family because scripts for towers of same family do the same thing with increasing numbers for each tier. This means that one script can be defined and change values based on tower tier.

# Create tower visual

TODO: explain how to add sprite to scene

# Write tower script

1. Find your tower on this website: https://interactive.youtd.best/towers/
2. Read the specials and spells section to understand what the tower does.
3. Press on the "Toggle Triggers" button to open the triggers section. Some towers do not have this.
4. Press again on individual triggers to see contents.

Look at existing towers and how their scripts are implemented.

Read the following page for an in-depth description: [How to script a tower](https://github.com/Praytic/youtd-godot/wiki/How-to-script-a-tower).