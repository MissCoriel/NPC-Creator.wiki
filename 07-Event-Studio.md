![](https://i.imgur.com/ccN6XYR.png)

The Event Studio loads, edits and saves events in json format. The Studio itself is just a box that holds completed events.  Use the buttons on the bottom to engage various controls:
## 1. Start New Event
This control opens the event studio further to begin construction of a single event.
## 2. Edit Event
This control puts the selected event in the window back into the editor for you to edit further.
## 3. Load Event.json
This control loads an event json you have completed already.  It will load both `Include` and `Load` type jsons.
## 4. Load Json from Game
This control is for loading an event file extracted from an XNB.  You can use this to load vanilla events for editing.
## 5. Paste Event
Paste an event in a text field to add to the list.
## 6. Copy Event to Clipboard
Copies selected Event to the clipboard so you can paste it elsewhere.
## 7. Save Event File
Save the listed Events above into a json that you name.  If you wish to make a set of events for a NPC, you must give the event file the name of the map it represents. (_ex: Farmhouse.json_) 
_Note_:  Event Studio is standalone and doesn't need a loaded NPC to run.  To place events in with a NPC, you must save the files in their _assets/Events_ folder.
![](https://i.imgur.com/SkU5UY5.png)
## 1. Event ID
Once you have clicked **Start New Event**, you will be taken to the Actual Studio.  To start, you must either give a Main Event ID, or a Sub Event ID.
* **Main Event** - Numerical ID used in all events.. Try to at least have 8 number and use a 4 digit unique prefix for you (_Example: I use 7989XXXX for my events so I can start a Main event with 79890000).
* **Sub Event** - A Named ID event usually called from forks in the event code.  (_Example: pamHouseUpgrade_)
_NOTE_:You cannot have both IDs at the same time.
## 2. Conditions
Once you have set an ID, click **Begin Event**.  If you placed a Main Event ID, the Conditions Group will open.  You must give the requirements the player has to meet for this Event ID to play.  Each button is self-explanatory and has context windows to help decipher their meaning.
### Dialogue Not in Progress
This Condition checks for `Conversation Topics`.  These are special flags that give some NPCs something particular to say from events and can last several days before expiring.  `Introduction` is an example of a conversation topic.
### Not a Festival Day
This condition checks to see if today has a festival or not.  If not, then the condition is met.
### No Festival in X Days
Checks how many days it will be before the next festival.  If the number of days is greater than the condition's given amount, then the condition is met.
### Not these days of Week
This condition checks for the listed days.  If the game day is **not** one of the listed days, the condition is met.
### Percent Chance
This condition generates a roll.  If the roll is successful, the condition is met.
### NPC is Invisible
Checks NPC to see if they are invisible.  If so, the condition is met.
### Weather Condition
Checks if the day is `sunny` or `rainy`.  If the weather matches the condition, then the condition is met.
### Must Be X Year
Checks the Game Year.  If the Year is the given number, then the condition is met.
### Not This Season
Checks the season, if the current season is **not** the season in the condition, then the condition is met.
### Dating NPC
Checks to see if the farmer is dating the given NPC.  If so, the condition is met.
### Finished Joja Warehouse
Checks to see if you completed the Joja Warehouse.  If so, the condition is met.
### FarmHouse w/ 2 Upgrades
Checks to see if you acquired at least two upgrades for your home.  If so, the condition is met.
### Must Have X Money
Farmer must have the stated amount of gold with them in order to meet the conditions of this event.
### Married to NPC
Checks to see if the farmer is married to the given NPC.  If so, the condition is met.
### Secret Note Seen
Checks to see if you've read a secret note by it's ID.  If so, the condition is met.
### Farmer is X,Y
Checks to see if the farmer is in specific coordinates.  If so, the condition is met.
### Bottom of Mine X Times
Checks how many times the farmer has made it to the bottom of the mines.  If the amount equals the stated amount, the condition is met.
### X Open Inv Slots
Checks how many inventory slots are open within the farmer's inventory.  If the amount match the stated amount, the condition is met.
### Has Seen Event
Checks what event IDs are listed in `seenEvents`.  If the ID stated is within the list, the condition is met.
### Has X Friendship Points
Checks the stated NPC's friendship points.  If the NPC's FP matches the condition, the condition is met.
### Farmer Gender
Checks the farmer's gender.  If it matches the gender stated, the condition is met.
###Has Item in Inventory
Checks farmer's inventory for stated Item ID.  If found, the condition is met.
### Played more than X Days
Checks how long the player has played in game days.  If the days equal the stated amount, the condition is met.
### Has Not Seen Event
Checks for an Event ID in the `seenEvents`.  If the ID is **not** in the list, the condition is met.
### Not Recieved Mail ID
Checks `mailReceived` for the stated Mail ID.  If the ID is **not** in the list, the condition is met.
### Not Married to NPC
Checks to see if the farmer is **not** married to the stated NPC.  If not, the condition is met.
### NPC is Present
Checks to see if the stated NPC is in the same map as the event.  If so, the condition is met.
### Has Response ID
Checks `questionsAnswered` for the stated ID.  If the ID is found, the condition is met.
### Shipped X Items
Checks to see if the farmer has shipped a given amount of a given item.  If this is true, the condition is met.
### Time Frame
States the time where the event can be played.  If the game time is between the stated time frame, the condition is met.
### Day in Season
If the current game day is the stated day in the season, the condition is met.
### Mail a Letter
Used to send mail in the FarmHouse.  If used, the event must be `null`.

## 3. Event Commands
Once your conditions are met, you will need to click **Begin Main Event** and set up the initial commands with it's interface.
![](https://i.imgur.com/6qmEm0J.png)
* **Event Music** - Contains a list of Music IDs you can play in an event.
* **Can be Skipped** - Adds the _skippable_ command to the event to make it skippable.
* **Starting Viewport** - Where the camera starts in the event.
* **Present Actors** - Using the fields, you must add in the characters being used in the Event and click **ADD** for each.  The farmer must be a part of the event even if it is not used.
_Note_: Event Studio creates a temp file of all present actors for the Event so you don't have to select them from the whole list.
* **Commit and Continue** - Adds the initial commands to the **Event Commands** list and returns to the Event Window.

If you selected to start a **Sub Event** you would of been taken straight here.  Using the buttons in the Event Commands group, you can assemble events by adding them to the list.  You may delete and clone commands with the appropriate buttons on the right side.  You may also move single commands up and down to fine tune your commands.  When you have finished your Event, press **Complete Event** to be taken back to the Main Studio Window.
Your event will appear in the list and you may Start a new event or Save the file.
### Add Big Prop
This Command adds an object to the Event Map at the coordinates specified.  Uses craftables.png
### Add Conversation Topic
Create a Conversation Topic of your own.  If you do not set a day, the topic will last 7 days.  NPCs must have the name of the topic in their dialogue.
### Add Cooking Recipe
Add the stated Cooking Recipe to the farmer.
### Add Crafting Recipe
Add the stated Crafting Recipe to the farmer.
### Create Lantern
Add a light source to the sprite of your choice to a specified part of the map.  Uses springobjects.png
### Add Mail Received
Puts a `mailID` within you `mailReceived` list.
### Add Object
Places an object into the event.  Uses springobjects.png
### Add Quest
Adds the quest ID you state.  **NOTE:** NPC Creator does not handle quest modding.. use at your own risk!!
### Temporary Actor
Add a temporary actor to the event.
### Place Item on Table
Place an item on a table with specified coordinates.  If at the farmhouse, it will place the item on the default table.
### Advanced Movement
Command a NPC to walk in a complex pattern, can be looped.
### Change Ambient Light
Change how the lighting looks in the event.  The variables are subtractive.
### Animate Actor
Animates an NPC, Opens a small animation studio.
### Attach NPC to Temp Sprite
Places an NPC with the most recent Temporary Sprite
### Change Location
Switch the map in the event.
### Change Map Tile
Switches Map tile to something else. This is an Advanced control.
### Change Actor Portrait and Sprite
Changes the selected NPC's Portrait and Spritesheet to the designated keyword.
### Change to Temporary Map
Switches the event to a temporary map.
### Start Cutscene
Starts a special scripted event.  This is an advanced control and NPC Creator cannot create cutscenes.
### Activate Action
Target coordinates will simulate the player pressing the action button.  Can be used to open doors.
### Emote
Shows an emoticon on top of NPC or farmer.
### End Event
This is a collection of the various ways to end an event.
### Change Farmer Eyes
Set how you wish the farmer's eyes to look for a small amount of time.
### Change Actor Facing
Sets the direction in which the NPC or farmer is facing.
### Fade in Scene
Blinks to black and fades in.
### Eat a Food
Farmer consumes whatever item ID is given.
### Event Fork
If condition met, forks to a subevent.
### Add Friendship points
Manually add more FP to a NPC.
### Global Fade
Fades to black, then blinks back
### Global Fade to Clear
Fades to black, if given a fade in time, will fade in at the set time.
### Create Screen Glow
Screen Glows at the color given for a given amount of time.
### Stop all Actors
Stops all movement.
### Hold Item Over Head.
This isn't supposed to be there.. I'll delete it later.. It can only work for specific things and isn't useful outside of vanilla.
### Jump
Causes NPC or farmer to jump
### Make Map Props Invisible
The object within the given coordinates will become invisible
### Mail a Letter
Puts the given Mail ID into the mail to read.
### Create a Message Box
Creates dialogue that is not attached to any NPC.  Not all Dialogue codes work with it.
### Move Actor
Moves NPC or farmer
### Insert Pause
Holds commands for the given miliseconds.
### Play Music
Plays music
### Play Sound FX
Plays sound fx

* _ToDO: Explain each button_
![](https://i.imgur.com/ky8tkUP.png)
**IMPORTANT**: If you intend to use these event files, you must name the files after the map they are to be used on (_Example: BusStop.json_).  When placed in your NPC's _assets/Events_ folder, they will take the file name and build the patches according to the filename.