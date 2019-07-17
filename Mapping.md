# Guide to Mapping
***
If you have Byond installed you already have Dream Maker the editor that is used to edit and create the maps, sprites and code for Byond games. Dream Maker(DM) can be found in the same folder as your byond.exe along with two other dream ____ programs that Byond comes with. DM's icon is a smaller version of byonds blue icon with a wrench and pliers make sure you select the right one. To use DM you need to have the data associated with the game you want to make changes to.

The code for Russ Station can be found [here](https://github.com/RussStation/RussStation) to download it you have two options. You can either download the files as a .zip or you can make a clone using git. Personally for first timers who just want to experiment I recommend downloading the .zip by clicking on the green clone or download button in the top right and then download zip. In order for you to submit maps or changes to the server you will eventually want to learn git but for now this will do. Once you have the .zip file extract the files and you are ready to start mapping.

Now that you have the code downloaded you can open the folder and locate the file russstation.dme
(*you may not see the .dme extension*)

[[images/russstationdme.png]]

Open the dme using Dream Maker and you will get a window with three panels. The only one with anything in it should be the left one where you should see the file system of the code.

[[images/mapping2.png]]

To get started we will open Box Station as an example map. 

In order to open Box Station go to the .dmm file and double click it.
```
_maps
  map_files
    BoxStation
      BoxStation.dmm
```

When opening a map your right pane will turn black and load for a minute or more, be patient. When you first open a map it may be hard to tell what's going on.

[[images/mapping3.png]]

In order to declutter a little you want to hide the areas which color each room. To do this you will go to the Layers menu in the top toolbar and in there toggle Area and then toggle Only Show Selectable Layers.

[[images/mapping4.png]]

This should make it a little easier to see what's going on and you will get back to editing areas later. For now you can take a look around Box Station and see how a finished map looks. You move the camera either by using the minimap in the top left or using scroll wheel to scroll vertically and ctrl + scroll wheel to scroll horizontally. Once you've looked around enough you may want to make a new map file to experiment with.

Creating your new map is done by clicking New... in the file menu. You will get a popup where you can decide the type of file and the name/location of that file. The type should be a Map File (.dmm). In the name field you should type `_maps\map_files\Your_Map\Your_Map` the dmm extension will be automatically added.

[[images/mapping5.png]]

After making your map file you need to set its dimensions. The x and y values are height and width and z is for vertical levels, however we will probably *never* use multiple levels so z should **always** be 1. The height and width for a station map also have predetermined a predetermined size of 255x255 in order to prevent cases where connected maps have different side lengths.

[[images/mapping11.png]]

Now you are ready to start creating/editing maps. You may have noticed that your left panel has also changed. It should be in the objects tab now, you can switch between the object and file panels using the tabs at the top

[[images/mapping6.png]]

The remaining 3 layers besides areas are turfs (ground and walls),  objects (items and machines), and mobs (creatures and animals). In the object panel there is a section for each of the 4 layers. You will start by laying out the floor plan with turfs. There are two types of turfs, closed and open, closed turfs are walls and open turfs are floors. Any object with an icon is likely usable however you should make sure that it doesn't have unwanted features like being indestructible or a different atmos mix.

The next layer is objects, when editing objects DM defaults to replacing any objects on a tile when you add a new one and it will only preserve them if you ctrl click. In order to reverse this functionality you can go into options>click behavior and change it to click to insert instance.

[[images/mapping7.png]]

The majority of the objects you will be adding when mapping are items, effects, machinery, and structures. Effects are mostly used for decals and window spawners. Window spawners are found under obj>effect>spawner>structure>window, they are used as a more efficient way to make windows with grilles under them. Normal windows are found under structures along with other objects such as wiring, and closets. Machinery is somewhat self explanatory but includes computers, machines, and atmospherics items.

If an object isn't facing the direction you want it to by default you can check in the instances pane between the object panel and the map pane to see if it has an instance that is facing the required direction.

[[images/mapping8.png]]

If you can't find the right direction in there you need to generate it yourself, to do this right click the top-most item in the instances pane and select Generate Instances from Directions (**do not** select Generate Instances from Icon-states).

[[images/mapping9.png]]

The mob layer is mainly used to place down simple_animals such as department pets, and enemies in away missions. Now you have the basics of mapping down and can get started and explore the possibilities. Other vital ideas such as Areas, atmos, and power will come in a different guide if people are interested. 

## Editing Instances
***
Editing instances, variable editing, or var editing is the mappers way of taking a generic object and giving it unique properties. Instances of objects are shown in the previously mentioned instance pane, each instance is the original object with slightly different variables. Notice that when you want to make a version of an object that faces a different direction you generate instances based off of the directions. Directions are one of the variables that DM will edit automatically for you however it is also a good place to start for var editing. To get started with var editing right click on one of the options in the instance pane and click New Instance (you can also right click on and select an item in the map and select edit to directly edit that item).

[[images/mapping10.png]]

A window will pop up with a very long table with two columns. This long list of variables can seem very intimidating to a new user however you should understand that 90% of these variables can be ignored. 

The main ones you need to know
```
desc                  The examine text
dir                   The direction
name                  The name
req_access_txt        Required accesses all(should be 0 if using req_one_access_txt)
req_one_access_txt    Required accesses only one(should be 0 if using req_access_txt)
```
All of the variables except dir should be enclosed by quotation marks `"`

Dir is what is changed when DM generates instances from directions. Byond can handle 8 directions, the cardinal directions and the diagonal directions, ss13 on the other hand only deals with 4 so the directions you can use are 1(up), 2(down), 4(right), 8(left).

The "req_access" variables are used to determine if a player has the required access. the normal version requires the player to have all associated accesses while req_one_access makes it so the player only needs one of the associated accesses. You can find a list of all the access numbers [here](https://github.com/RussStation/RussStation/blob/master/code/__DEFINES/access.dm) 
For example the door to the captain's quarters might have

`req_access_txt = "20"`


## Additional Resources
***
https://tgstation13.org/wiki/Guide_to_mapping

https://tgstation13.org/wiki/Map_Merger

https://github.com/SpaiR/StrongDMM/releases