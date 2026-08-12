# Getting Started
This page goes over the basics, and what you'll probably find yourself doing repeatedly whilst testing your content.

## Submission Format
First things first, to even get your content to load inside of the sandbox your content must be formatted in a specific way.

Create a **Folder** and rename it to whatever you want to call your object. This folder acts as the container of your object, all of the code and models should be contained within it.

![example object folder in explorer view](example-folder-explorer.png)

Within the folder you just created you must insert 3 things into it:
1. A `ModuleScript` named `X_Server`
2. A `ModuleScript` named `X_Client`
3. A `Model` named `X_Model` (it's also recommended that the Model has a set [PrimaryPart](https://create.roblox.com/docs/en-us/reference/engine/classes/Model#PrimaryPart))

For each of these you must replace "X" with the name of your object, so if your object is named `Example` your explorer view would look something like this:

![example object in explorer view](example-object-explorer.png)

Your object may also occasionally require a `X_Common` module if needed, but for our current example it won't be necessary.

## Uploading and Testing
Now that we have our example object in the correct format, we must now upload it to the Roblox Creator Store and then load it into the sandbox to test!

### Uploading
1. Right click your object's folder > `Save / Export` > `Save to Roblox...` <br/>![save to roblox](save-to-roblox.png)
2. Select `Development Item`, then `Model` and then press **Save** <br/>![configuration](configuration.png)
3. After the model has been uploaded to Roblox, open the configure link in your browser<br/>![](uploaded.png)
4. Scroll down to the `Distribution` section, enable the `Distribute on Creator Store` toggle and then press `Save Changes` <br/>![](distribution.png)
5. If your model gets moderated by Roblox you may have to make some changes to your model, follow the [troubleshooting guide](../troubleshooting-moderation/troubleshooting-moderation.md) if you need help getting it uploaded.

Congratulations! You should now have your object up on the Creator Store and it should now be ready to insert into the sandbox for testing.

### Testing in the Sandbox
1. Copy the ID of the object you uploaded to the Creator Store to your clipboard. (it can be found in the URL of the configure page if you still have that open) <br/>![](url-id.png)
2. Join the [sandbox place](https://www.roblox.com/games/2593700044/projoosb) on Roblox and put your object's ID into the `[load asset id]` textbox and press `Enter`, by default this will insert your object as an "item" (we will go over the differences between items and structures at a later point) <br/>![](load-asset-box.png)
3. If everything has worked well you will see your object's name appear on the board. Congratulations! <br/>![board](board.png)

You can now spawn your object by typing in it's name into the `[insert object]` textbox and pressing the `insert` button. You can also optionally add a [JSON](https://www.json.org/json-en.html) state to your object if needed.

![](insert-object.png)

## Next
If you want to learn more about the nature of submissions and objects, read about the [Windgate Object Model](../windgate-object-model/windgate-object-model.md)\!