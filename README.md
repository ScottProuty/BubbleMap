# 🫧 BubbleMap

BubbleMap is a small, visual note board for jotting down tasks and ideas as "bubbles" you can drag around, link together, and organize like a mind map. And there are colors!

## Two ways to use:
### Web version
This is the easiest to use - just go to the [BubbleMap website](https://scottlprouty.com/BubbleMap) and you're there. 
The web version saves your work in your browser's local web data files - note that these will be erased if you clear your browsing data via your browser's settings! It is recommended to make use of the **Save Backup** and **Recall Backup** buttons to backup and move your data. This also means that your work is not automatically synced between browsers or devices.

### Desktop version 🆕
If you prefer to use BubbleMap as a separate, standalone application.
The desktop version stores your data in the local documents folder.
There are versions for Windows, Linux/Ubuntu/Debian, and macOS (Apple silicon), and macOS (Intel silicon). Note that I mostly only test on Windows 11, so if you find bugs please let me know in the Issues section.

Find the latest version for your OS in the [**Releases**](https://github.com/ScottProuty/BubbleMap/releases) section.


## How to use BubbleMap

### Creating a bubble

Click the **+** button in the top-left corner, or double-click anywhere on the empty canvas to write a new idea. Type a title and press **Enter** to create it, or press **Tab** to create it and jump straight into writing a description.

### Viewing and editing a bubble

Click a bubble to expand it. While it's expanded you can edit its title and description, mark it done, or delete it.

### Linking bubbles together

Drag a bubble and drop it on top of another one to link them. The bubble you dropped becomes a "child" of the other one, shown with a line connecting them. A child bubble's color blends with its parent's, so related ideas are easy to spot at a glance. A bubble can have more than one parent if you link it to multiple bubbles.

### Moving things around

Bubbles automatically drift to settle near whatever they're linked to. Drag a bubble somewhere new and everything else adjusts around it. Pan around the board by clicking and dragging empty space, and zoom in or out with your scroll wheel.

### Marking a bubble done

Expand a bubble and click **Mark as Done** to clear it off the board. You can find everything you've completed later by clicking **Done List** in the toolbar, sorted by when it was finished. From there, you can also **Unmark as Done** to bring a bubble back.

### Deleting a bubble 

Expand a bubble and click **Delete**. This removes it permanently!

## Settings

Click **Settings** in the toolbar to:

- Turn on **Show Completed** to unhide "done" bubbles on the board
- Adjust bubble physics: how strongly bubbles push apart from each other and how far apart they like to sit
- Save a backup of everything on your board
- Recall a backup (warning: this overwrites the current state and cannot be undone!)

## No nonsense

BubbleMap doesn't have an account system or a server storing your notes, primarily because I don't know how do do that.
The upside is that this makes everything private and local.

## Was this made with AI?
Yes. But don't worry - I'm ashamed of it. Here's why I think I'm still worthy of love:
I created this tool with myself as the sole intended customer. I will never make money from it. I only posted it here in case it might help someone else, too. 
We all have mixed feelings about AI, and I'm trying to be mindful of my usage and reliance on it. Personally, I don't like how it came about, and I feel just a little bit dumber every time I submit a prompt. 
For what it's worth - while creating this application, I gave the AI zero creative control. I precisely directed each feature and detail, down to how much hue/saturation/lightness should change between linked nodes. I created the favicon art in Inkscape, my favorite ([open-source](https://gitlab.com/inkscape/inkscape)) vector drawing tool. The AI allowed this project to come together - not just quickly, but at all. I reviewed all the code, and where I knew how to make a change I'd do it myself. 

So, that's your disclaimer. 

## Want to support me?
Don't. 
Now scram - give that money to your favorite Wikimedia Foundation.

## License
MIT license because that sounds smart. idk
