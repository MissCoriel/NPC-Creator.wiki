![](https://i.imgur.com/9YbLaK3.png)
# Getting to Know the NPCDispositions Window
The most important part of your NPC is their Disposition.  Without it, or if it has an Error, your NPC will not appear in game.  This window will make it less likely that you will have an error:
## 1. Vital Stats
This section handles some of the basic information:
* **Display Name** - This is the name you will see when speaking or interacting with the NPC.  It doesn't have to match the **System Name**.
* **NPC Age** - Can be _child, teen,_ or _adult_.  If _child_ is selected, you will not be allowed to select _Can Marry_.
* **Manners** - Can be _rude, neutral,_ or _polite_.  It has no impact in the game aside from some rare hardcoded dialogue.
* **Social** - Can be _shy, neutral,_ or _outgoing_.  It has no impact in the game aside from some rare hardcoded dialogue.
* **Optimism** - Can be _negative, neutral,_ or _positive_.  It has no impact in the game aside from some rare hardcoded dialogue.
_NOTE_: All Data must be completed in this area
## 2. Home and Birthday
This section handles the home situation:
* **Villager** - Decides if the NPC is considered from _Town_, _Desert_, or _Other_.  This affects certain events.
* **Birthday** - Select a season and day for their birthday.
* **Starting Location** - This is where the NPC starts when the game begins and each day.  You may type a custom location.
## 3. Love and Relations/Pregnancy Role
The following fields are optional:
* **Love Interest** - It isn't used in the game so leave null.
* **Relationships** - You can create ties to other NPCs using this format: _Abigail 'daughter'_ (<NPC> '<Relation>')
* **Pregnancy Role** - This is made special for those who want to use the Pregnancy Role Mod.  By Checking the support box, you make your NPC require to have Pregnancy Role to work properly.
Leaving this whole area alone will not harm the NPC.
## 4. Alternate Disposition and Generate Disposition
Generating disposition will make the disposition file for your NPC.  If you're an advanced user, you may have one alternate Disposition if you so choose to.  You do not have to check the alternate disposition if you have no use for it.  If you wish to make an alternate, do not click Generate until after you've made the Alternate Disposition.
## 5. Alternate Disposition
If enabled, you must fill in the new information, if there is something you don't want to change, you will have to set it as the original.
* **When** - uses Content Patcher Conditions in order to tell when the alternate disposition is used.