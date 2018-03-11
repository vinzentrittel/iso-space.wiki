## Setup
If you are not going to use the default scene (so in most cases!), add the _Inventory prefab from the Prefabs folder to the hierarchy. Then you are ready to start.


## Creating Items
First you should load in your object and make it a prefab, and store it in the Prefabs folder. Now load in the inventory icon for the object and store it in Sprites/Items as .png files. Open them in the Unity Editor Inspector and set Texture Type to 'Sprite (2D and UI)' and they can be used as items.

To make the inventory know about what model is related to what item, it needs a new entry in the database. Insert the following structure in the Assets/StreamingAssets/Items.json folder

	,{
		"id" : a_unique_number,
		"name" : "a_name",
		"handle" : "the_image_name_without_png_extention",
		"prefab" : "the_prefab_name",
		"descr" : "an_ingame_description_of_the_object"
	}

The entry must be inserted before the last closing ] right at the bottom of the file. Also note the comma in front of the the {.


## Hovering Description
To prevent the player from being lost, you can make a descriptive text hover over any object.

First add the ItemController/QuestItem script. Insert the Display Text in the Inspector. Below, the script prompts for Hover Text.

See the ItemUtils prefabs and drag and drop the _HoverText prefab onto the target object. And drag and drop the fresh instance into the Hover Text slot.


## Interact With The Items
To store items from the ground in your inventory, attach the StoreItem script (Assets/scripts/ItemController) onto the prefab. After, change the ID in the inspector under Store Item to the unique one from the database. Also check the Collider's (e.g. Box Collider) "Is Trigger" option.

To move around items, attach the MoveItem script from the same directory to the prefab. Also check "Is Trigger".

You can now pickup stuff with E.


## Contain Items
To make a lootable box, dresser, ... make all contained item prefabs children to your container and throw the ItemContainer script on there. Check "Is Trigger". Finished.


## Making Things Solid
All objects we created so far are walk-through only. To change that uncheck the objects "Is Trigger". In the menu bar choose GameObject>Create Empty and make this object a child to the item. In the inspector, right click on Transform and click on Reset.

Now Add Component>Physics>Sphere Collider (or whatever shape fits best), adjust the Collider settings in the Inspector, and check "Is Trigger". Drop the TriggerItem script on the Empty, and you are set up.

You can use this procedure for items (movable and storable) as well, as item containers.

## Interact With The Environment
There is a little bit of coding involved if you want to trigger certain behavior, but bear with me.

Throw the ItemUtils/_Trigger prefab on the object, you want to interact with. Now go to the inspector and insert the Trigger Item id (see database). If the player collides with the _Trigger and they have this item currently in their inventory, the _Trigger will, … well trigger a certain behavior.

To define such behavior, define it in a separate script and let the component implement the TriggerObject.Action interface. Define the to be triggered behavior by implementing the pure virtual execute() function.