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
9. Repeat for other towers in the family.

# Create tower script

1. Right click on `Scenes/Towers/Instances` and select "New Script...".
2. Enter "Tower" in the "Inherits:" field.
3. Script name must follow this format: "[name of first tier tower without spaces] + 1". For example: "TinyShrub1.gd".

The script(.gd) file is used to define tower spells and effects. Only one script is created per tower family because scripts for towers of same family do the same thing with increasing numbers for each tier. This means that one script can be defined and change values based on tower tier.

# Create tower scenes

You don't need to do this step if the assets for the visual are not ready. If you don't create tower scenes, then the default `Tower.tscn` will be used.

Current process is the following:

1. Right click on `Tower.tscn` in file panel in godot editor.
2. Select "New Inherited Scene", a new scene inheriting from `Tower.tscn` will be created.
3. Save the scene (Ctrl+S).
4. Enter scene name. Scene name must follow this format: "[name of first tier tower without spaces] + [tier number]". For example: "TinyShrub3.tscn".
5. Save in `Scenes/Towers/Instances` folder.
6. Repeat for other towers in the family.

The scene(.tscn) file is used to setup the visuals of the tower. Here you can add sprites to define how the tower will look. Note that you should not change the script of the scene in the editor. It will be automatically set to the script you created in previous step when the tower is created.

# Create tower visual

TODO: explain how to add sprite to scene

# Write tower script

Read the following page: [How to script a tower](https://github.com/Praytic/youtd-godot/wiki/How-to-script-a-tower).