![](https://i.imgur.com/qOqgw6R.png)
The Event Studio doesn't initially look like much as it is waiting for you to create events.  Click **Start New Event** to Begin.  When you've completed all your events for the file, click **Save Event File**.
_Note_:  Event Studio is standalone and doesn't need a loaded NPC to run.  To place events in with a NPC, you must save the files in their _assets/Events_ folder.
![](https://i.imgur.com/SkU5UY5.png)
## 1. Event ID
Once you have clicked **Start New Event**, you will be taken to the Actual Studio.  To start, you must either give a Main Event ID, or a Sub Event ID.
* **Main Event** - Numerical ID used in all events.. Try to at least have 8 number and use a 4 digit unique prefix for you (_Example: I use 7989XXXX for my events so I can start a Main event with 79890000).
* **Sub Event** - A Named ID event usually called from forks in the event code.  (_Example: pamHouseUpgrade_)
_NOTE_:You cannot have both IDs at the same time.
## 2. Conditions
Once you have set an ID, click **Begin Event**.  If you placed a Main Event ID, the Conditions Group will open.  You must give the requirements the player has to meet for this Event ID to play.  Each button is self-explanatory and has context windows to help decipher their meaning.
* _ToDo: Describe each Condition_

## 3. Event Commands
Once your conditions are met, you will need to click **Begin Main Event** and set up the initial commands with it's interface.
![](https://i.imgur.com/YEosl7M.png)
* **Event Music** - Contains a list of Music IDs you can play in an event.
* **Can be Skipped** - Adds the _skippable_ command to the event to make it skippable.
* **Starting Viewport** - Where the camera starts in the event.
* **Present Actors** - Using the fields, you must add in the characters being used in the Event and click **ADD** for each.  The farmer must be a part of the event even if it is not used.
_Note_: Event Studio creates a temp file of all present actors for the Event so you don't have to select them from the whole list.
* **Commit and Continue** - Adds the initial commands to the **Event Commands** list and returns to the Event Window.

If you selected to start a **Sub Event** you would of been taken straight here.  Using the buttons in the Event Commands group, you can assemble events by adding them to the list.  You may delete and clone commands with the appropriate buttons on the right side.  You may also move single commands up and down to fine tune your commands.  When you have finished your Event, press **Complete Event** to be taken back to the Main Studio Window.
Your event will appear in the list and you may Start a new event or Save the file.
* _ToDO: Explain each button_
![](https://i.imgur.com/ky8tkUP.png)
**IMPORTANT**: If you intend to use these event files, you must name the files after the map they are to be used on (_Example: BusStop.json_).  When placed in your NPC's _assets/Events_ folder, they will take the file name and build the patches according to the filename.