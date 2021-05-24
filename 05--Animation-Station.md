![](https://i.imgur.com/xZwy6cx.png)
# Getting to Know the Animation Station
Schedule Data has room for animations.  These are handled in animationDescriptions.xnb.  You can create your own animations using this section.  Remember that the schedules tick at 120ms per frame, so multiple frames will help slow down animations.
## 1. Frame Viewer
This calls your NPC's spritesheet and places it in the picturebox starting at frame 0.  Moving the number up will show you the corresponding sprite frame.  When you find the frame you want, you click one of the three buttons to place it in the proper area:
###Initial, Main, and Ending
**Initial** frames are the animation the NPC uses when they get started.  As such, **Ending** frames are played when the time to move on comes.  **Main animation will play in between until it's time to leave.  _Tip_:  You can put a single frame for all three if the animation is more of a stance, like sleeping.

The controls for The viewer are as the following:
* **Add Initial** - Adds the current frame to the Initial list.
* **Add Main** - Adds the current frame to the Main list.
* **Add Ending** - Adds the current frame to the Ending list.

## 2. Frame List
Here is where all the animation data is held before commit.. you can delete unneeded frames here as well.
* **Del and Clear** - Del is short for Delete Selected, thus deleting the highlighted frame.  Clear will clear the whole list.
* **Animation Name** - The chosen key for the animation.
* **Commit** - Parses the Key and Animation and adds it to the **Animation List**.

## 3. Test Animation
Before committing, you may test how your animation looks by pressing **Play**.  The animation will play as if it was in the game. It will repeat the Main Animation three times before going to the end so you can have a good look.
_Note_:  This system can be janky sometimes and you may need to press play more than once to fix it.

## 4. Animation List and Controls
Contained here is the list of animations prepared to be added to _Animations.json_
* **Generate** - Creates the animation file and places it in you _assets/anim_ folder.
* **Delete/Clear All** - Deletes a single or whole list.
* **Load** - Loads your animation file if it hasn't loaded.

Schedule studio acquires the keys of your animation and places them in the animation field for you to select with ease.