![](https://i.imgur.com/OWDqYit.png)
# Getting to Know the Dialogue Boutique
The Dialogue Boutique handles Dialogue for your NPC. It is then loaded into your _assets/dialogue_ file.  The Dialogue Boutique has 6 Parts:
## 1. Dialogue Key
This section holds basic dialogue keys for your NPC to use.  You can also add custom keys using the _Custom Key_ text field and **<-Add** button.  You **MUST** select between Normal or Marriage dialogue before the keys appear.  The only exception is if you loaded the Dialogue Boutique from the Schedule Studio, where it will load it's own keys.  Once you have committed your dialogue, the selected key will remove itself from the list in order to prevent repeats, which will cause issues.
## 2. Dialogue
This is the text field where dialogue is constructed.  You can use the **Dialogue Commands** to add in special codes or, if you're advanced enough, type in the codes.  Pressing **Commit** will add the dialogue key plus the dialogue you wrote in to the **Dialogue List**.
## 3. Dialogue Commands
This section carries the chat codes needed to create various chat functions:
* **Line Break #$b#** - This will split the dialogue to where you have to press a button to see the rest of the dialogue.  You can have as many as you like.
* **Full Break #$e#** - This will split the dialogue to where you have to speak to the NPC again to see the rest of the dialogue.  You can have as many as you like.
* **Farmer @** - This will add an _@_ on the dialogue, which stands for the farmer's name.
* **Farm %farm** - This will add _%farm_ on the dialogue, which displays the name of the farmer's farm.
* **Gender Split ^** - This will split dialogue where a certain gender will get one side.  (_Format: "Male Dialogue^Female Dialogue_)
* **First Child %kid1** - This will display the farmer's first child's name in dialogue.
* **2nd Child %kid2** - This will display the farmer's second child's name in dialogue.
* **Spouse %spouse** - This will display the name of the farmer's spouse.
* **Favorite %favorite** - This will display the farmer's favorite thing.
* **Pet %pet** - This will display the farmer's pet's name.
* **Show Time %time** - This will display the current game time in dialogue.
* **Elliot's Book %book** - This will display the book selected from Elliot's events.
* **Prerequisite $p** - This is intended to use for fallbacks from questions.  It searches for a certain dialogue response, and if found will show different dialogue compared to not found.
* **1-time $1** - This will make a dialogue appear only once and give a mail ID to consider it read.
* **Items [...]** - this will allow you to choose some items your NPC can randomly give.
* **Chance $c** - Adds a code to give the first dialogue a chance to display.  If failed, then the second part behind a Line Break will show instead.
* **Check State $d** - Opens a window that allows you to create a check for certain IDs.
* **Fast ? $y** - Creates a question that doesn't have response IDs.
## 4. Question Maker
The Question Maker is an easier way for beginners to make positive and negative question dialogues. Advanced users can just use the Dialogue Text Field to create their question.  Below is an explanation of each part of the Question Maker:
* **Positive and Negative ID** - these are the _Response IDs_ used in your question to mark your answers.  In the case of **Question Maker** one is set for positive, and the other is set for negative.. but they do not have to be specifically for that purpose.
* **Points Awarded/Taken** - Set the amount of _friendship points_ added or removed from each response.  While they are labeled as awarded and taken, you can put any number both positive and negative.
* **Fallback Key** - This is the chosen key name the dialogue will use after the question is answered and the same dialogue comes by again.
* **Positive/Negative Key** - These keys refer to the NPC responding to your answer.
* **Prequestion Dialogue** - A little bit of text to set up asking the question.
* **Question** - Ask the question.
* **Positive Response** - Give the answer for the _Positive ID_.
* **Negative Response** - Give the answer for the _Negative ID_.
* **Add Dialogue** - With a key selected, this will add the question to the **Dialogue List** and the Fallback, Positive, and Negative Keys to the Dialogue Key list.
## 5. Portrait Controls
This section provides a visual aid to choosing portraits for your dialogue.  You may cycle through the pictures by clicking on the arrow buttons on the number field.  The portrait will update according to the number.  Click **Add to Dialogue** to add the portrait code to your dialogue.  
If Dialogue Boutique is in Independent Mode, you can load a portrait file optionally.
## 6. Dialogue List and Controls
This contains the list of dialogue completed for your file.  Clicking on _Normal_ and _Marriage_ will cycle through both files, changing what is shown.  The Controls to the right are as follows:
* **Delete Selected** - Deletes the entry you have selected.
* **Edit** - Opens a simple Editor to fix/change dialogue.
* **Load Dialogue** - Load a json containing dialogue information... must have selected either _Normal_ or _Marriage_.
* **Save Dialogue** - Saves your dialogue file to your project.  If you worked on both types of dialogue, it will save both on it's own.  Schedule Dialogue Mode will save appropriately.
* **Export** - Saves your dialogue to an external file wherever you want it.
* **Create Overhaul** - Only usable in Independent Mode.  Takes your dialogue and creates a CP Mod as a Dialogue overhaul.
