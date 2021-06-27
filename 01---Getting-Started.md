Before we begin using NPC Creator, you should already have extracted all of the `content` folder from your `Stardew Valley` folder.  Place the extracted `content` folder to a place where it is easy to access.  Naviagate to `Maps/springobject.png` and paste a copy of the image in the `Common Data` folder for NPC Creator.  This will add images for certain event commands.

# Getting to Know the Main Window
![Main Window](https://i.imgur.com/Bx8tGNB.png)
## 1. NPC System Name
This area contains a pulldown textbox and the **<-Create or Load NPC Folder**.  The **System Name** of your NPC is used in two ways:
1. Creates the project folder
2. Creates the NPCDisposition Reference.
**Do Not Use Spaces in the System Name** This can cause problems.  To get started, type the name of your NPC in the Textbox.  If you have already started an NPC, you can use the pulldown menu to find the NPC on the list.  Once the name is chose or selected, click the **Creator or Load NPC Folder** button to load all the details of your NPC.  If you are creating a new NPC, you will automatically be sent to the __NPCDisposition Window__.
## 2. Project Data
This section contains information from the NPC's Disposition and, if uploaded, the __Profile Picture__ and __Sprite__ of the NPC.  If you have not created images yet, you can click the **Image Templates** button to place template sprites and Portraits in the NPC's Folder.  There you can edit them at any time(You will have to close the NPC Creator first to save them.).
The **Check Files** button allows you to see what important files you have or not.  Not having certain files can cause an NPC to be unresponsive.
## 3. Useful Links
This section contains links to the Stardew Valley Official Discord, where most modders meet, Cane's Modder's Resource, Stardew Valley Wiki: Modding index, and MissCoriel's Discord for support on the NPC Creator.  Click on the links to activate them.
## 4. Gift Taste Dialogue
This section gives the user the ability to customize what is said when a gift is given to the NPC.  You cannot use any chat codes from regular dialogue.
## 5. NPC Gift Taste List
This section gives you a list of every item in the game.  Select an item and then click on either **Like, Love, Dislike, Hate,** or **Neutral** buttons.  The Item's numerical ID will be added to the appropriate list.  You can remove Items from the list by selecting the item and clicking **Remove Item** below the list.
**Save** is just an extra save and only there in emergencies.  **Reset All** resets all fields as if you never edited them.  **Clear Gift Tastes** removes all items in the lists and resets the Item List.
## 6. Images
This section is for the user to upload their sprites and portraits.  They will be added to the __img__ folder in __assets__ with the filenames __spritesheet.png__ and __portraits.png__.  NPC Creator will use these images for other windows.(Except Event Studio).
## 7. Engagement Dialogue
This is disabled if your NPC is not datable.  Use this to customize what your NPC says to the farmer in the two days before marriage.
## 8. Controls
### Open NPC Folder
This will open your current project folder.
### Dialogue Boutique
This will open the Dialogue Boutique for your NPC.  If no NPC is specified, it will engage **Independent Mode**.  This mode can make dialogue overhauls or just edit existing dialogue without having a NPC loaded.
### Schedule Studio
This will open the Schedule Studio.  This window assembles your NPC's schedule and animations for said schedule.__see Schedule Studio__
### Manifest Creator
This opens the Manifest Creator, which is needed to create a mod.  If not opened, it will be opened when you attempt to make a content.json.
### Create Content.json
Takes all data and creates your content.json for your mod.  It will detect if your NPC is datable and if they have certain files (events, animations, schedule dialogue).  If all information is entered correctly, your mod should be able to run in Stardew Valley.
### About
Contains version information.

![Completed Main Window](https://i.imgur.com/QBUwmY6.png)
# Creating Your NPC
NPC Creation begins with the **System Name** type in the Name you wish to call your project and Click **Creator or Load NPC Folder**.  When this happens, your NPC's project structure will be made.  After creation, you will be taken to the NPCDispositions Window.  See **NPCDispositions** for details.
One your disposition has been made, the project details will display.  Upload your spritesheet and portraits using the **Images** section at the bottom to complete the basics of the project.  
## Gift Tastes
Take the time to customize the Gift Taste Dialogue.  Do not use any dialogue chat codes useable in the Dialogue Boutique.. they need to be kept simple.  Afterwards, use the *Item List* to select various likes, dislikes, loves, and hates.  If you do not add any items, the game will refer to all universal defaults.  Gift Tastes save each time you add or remove an item from the various lists.
## Engagement Dialogue
If your NPC is datable, take time to customize your **Engagement Dialogue**.  You may use dialogue chat codes to enhance the dialogue.

## Basics Complete
This is enough to cause your NPC to appear in game.  Click **Create Content.json** to form your content.json.
