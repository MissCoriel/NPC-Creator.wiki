![](https://i.imgur.com/yivw5GC.png)
# Getting to Know the Schedule Studio
The Schedule Studio creates the schedule of your NPC.  It comes with some preset keys, which you can make your own as well.  Locations can manually be added or Integrate Position Tool with NPC Creator to acquire exact coordinates from the game.

## 1. Schedule Studio Data
This section is where most of the schedule is made.  The controls are explained by the following:
* **Schedule** - This is the key list for your schedule.  These are not the only keys you can use, however it's a start if you're a beginner.
* **Game Time** - This allows you to place the exact time the NPC begins moving to the location given after.  Time is labled from 6AM - 2AM (0600 - 2600).
* **Location Selection** - A List of Valid locations your NPC can travel.  It is populated from _Common Data/ValidLocations.txt_  Which can be edited.  You can also add Custom Locations using the **Add Custom Location** text field with the **<- ADD** button.
* **Coordinates and Facing** - Numerical location in the given map.  Facing is listed as: _0=up, 1=right, 2=down, 3=left_. (format: _Xtile YTile Facing_)
* **Positioner Tool** - This is only enabled when the Positioner Tool has been integrated.  Select the different files you've saved and use the location data from there.
* **Animation Set** - As an Option, you may add an animation from your Animations file.  If you have no animations file, you can open the **Animation Station** by clicking **Create Animations**.  Leave blank if no animations are present/needed.
* **Dialog** - Use saved schedule dialogue with it's special keys.  If you haven't made schedule dialogue, you can click **Create Schedule Dialogue**
* **Create Schedule Dialogue** - Opens **Dialogue Boutique** in _Schedule_ mode.
* **Add to Schedule List** Adds data to the **Schedule Task List** If using Position tool, use instead **Add to Schedule ->**
## 2. Schedule Task List
This is a list of all the tasks for the current schedule key.
* **Remove Selected** - Deletes the selected data.
* **Clear All Data** - Deletes all Data.
* **Commit** - Parses the data into a schedule, then sends it to the **Schedule**.
## 3. Schedule
Completed schedule data is stored here before completion.
* **Generate Schedule.json** - parses all information into schedule.json for your NPC project.
* **Load File...** - Load a schedule.json from somewhere else.
* **Export** - Save your schedule.json somewhere else.
* **Delete Selection** - Deletes the selected schedule.