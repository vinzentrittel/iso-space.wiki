Find all implemented features and a link to the specific manual in the list below:
* [The Inventory](#the-inventory)
* [The Item Database](#the-item-database)
* [The Items](#the-items)
* [The Item Container](#the-item-container)
* [The Trigger Item Script](#the-trigger-item-script)
* [The Quest Item Script](#the-quest-item-script)
* [The Item Feed](#the-item-feed)
* [The Trigger Object Script](#the-trigger-object-script)
* [Fine Tuning The Prefabs](#fine-tuning-the-prefabs)
* [Change Log](#change-log)

## The Inventory
The inventory is quite easy to set up. Just create an empty GameObject in the scene, name it whatever you feel like. Only two more things left to do. First go to 'Add Component' in the empty's Inspector and select scripts→Item Database. You now have all the item information available, for the whole game. Great!

But you want to use it, right? So we want a system to actually do something with the data. With the empty GameObject still selected, click 'Add Component' and scripts→Inventory.

Look again in the Inspector. There is an options available. Stack Size, so the number of items of a kind – sharing the same ID – allowed to be stacked, i.e. allowed in the inventory.


## The Item Database
It gets a little more technical, unfortunately. But not too much. The information, that are required for now are the following: 

	id:	A unique identifier. Only items sharing the same id will be	
		stacked.
	name:	That is the identifier, the user will end up seeing.
	handle:	all data have a handle, textures, images, icons, sounds will use
		this name, in the related file.
	prefab:	the big exception. This is the name of an attached prefab. Objects
 		may or may not share the same handle or id. They are independent.
	descr:	The description, that may end up in an info box, displayed to the
 		user. Get creative ;)

Why is that important to you? Well for a new item you are creating, you will need to provide at least some information. If you don’t know what the handle or the prefab will be, or miss a description, fear not, you will get an error message, but the system will work with the data provided. Only id is really necessary to introduce an item.

Unfortunately I don’t have a script, for adding stuff to the database right now. However it is stored in Assets/StreamingAssets/Items.json. The data format2 is easy to grasp, so for now you may want to add items manually. If there is a mistake (missing comma or quotes), the item system should warn you. If you are entering prefabs, that do not exist yet, or handles, the system will also warn you, but most things will work. Messages in the Unity console are mostly friendly reminder to add a missing component.


## The Items
That’s where the fun begins. Just create / import / draw / I don’t know, you guys are the artists :P your object and click ‘Add Component’ scripts→StoreItem. Fair enough. The downside, the object must have a Collider attached, and the option “Is Trigger” must be checked. Or else, you won’t be able to interact with the items altogether.

And a second look in the Inspector reveals the Item ID box for the StoreItem script. 0 is an invalid id, so you must get one from the database.

Action Key is irrelevant to you and will be removed soon.

In fact, you can use the system right now. Run to your freshly created item, press the action key (E) and the item goes straight to the inventory. Great! 

And stays there. You can test it only, if you use the test build and are using id 1, by pressing Q. That will dump the item to the ground. This ‘feature’ will be removed.

Also note, that the item can only ever be restored, if prefab to the ID is set to the right name of the objects prefab. That has performance reasons.


## The Item Container
[Major Change:] 
Only picking up items from the floor. They are dirty, and we are no animals, right? So you can store items on desks, dressers, in front, on top, under, left, right, inside, well everywhere to be honest. If the item itself is unreachable to the character, because of one of these reasons, make the item ‘blocking’ access a container, by adding the script ItemContainer. All the items that are to be contained must have StoreItem script attached and must be children to the container object.

And you may notice, that it does not work like this. We are left with two options.	
One: check the “Is Trigger” of the Collider component. If you do this, you can walk through the furniture and that is probably not, what you want.	
Two: store an Empty Object inside the container and Add Component>[Sphere/Box/…] Collider, check “Is Trigger”. Now add the TriggerItem script to this Empty. 	
To adapt the bounding box, you may want to reset the position and size of the Empty by right clicking on Transform>Reset.

Pick up the items from a container: Great fun!


## The Trigger Item Script
I liked this feature so much (see the section above), that I made it available to all physical components: StoreItem, MoveItem, ItemContainer. An object with this script attached will call its parents public OnTriggerStay(Collider) function. (MoveItem.OnTriggerStay, StoreItem.OnTriggerStay or ItemContainer.OnTriggerStay in that order)

Create a children without a renderer attached and use it's box collider as a trigger, by checking "Is Trigger" and adding the TriggerItem script. 

To not confuse the feed update too much, make sure that the very item, has it's "Is Trigger" unchecked. 


## The Quest Item Script
A player might be overwhelmed with the sheer number of object in a scene. They might not be able to tell the importance of an item, or if they can even interact with it. This is the purpose of the QuestItem script. It snaps a 3D text to an object and keeps it relative to the isometric camera angle.

To create your own text – other than the prefabricated ItemUtils/_HoverText – make sure a Text Mesh component is attached to your text object. Add whatever components you need. To keep things organized, make your new object a child to the target item.

Now add the ItemController/QuestItem script to the target item (not the text object!) and alter the Display Text inside the Inspector view.

Note that the script prompts for a Hover Text instance. This is where you pass the instance to your custom text object. Prefabs have to be an instance in the scene first.

If the hovering text should be disabled from a script, call QuestItem.HideText().


## The Item Feed
Okay! You will have seen, … well nothing, cause there is nothing to be seen. What a shame.

Go ahead to the inventory object in your hierarchy. Right click→UI→Canvas. Here we will draw everything required. Add the script ItemFeed, we will inspect it’s settings later. For now, add a Panel to this canvas (Right click→UI→Panel). This is the background graphic for the panel, be nice, attach a Layout (Add Component→Layout→choose one). It would work without I guess, but that is pure madness.

The great advantage comes with the next step, the actual display slots. A slot is just another panel and child to the feed panel, we just created. And the slot must have one UI→Image and UI→Text as children.

If you let the Layout handle position and scale of this slot, you can now simply copy paste your blueprint slot and they will be nicely arranged.

Now for a dirty hack. To mark a new update on the feed, we highlight the top element in the list. So select the first slot and Add Component→UI→Effects→Outline. The settings are handled through the script, so no need to adjust anything, right now.

Almost finished, you can now revisit the canvas, we created in the first step and drag and drop it’s child – the feed panel – from the Hierarchy view right inside the Feed Label box in the Inspector under Item Feed. But wait, there is more.

Fade Away Speed sets the time it takes, for the whole feed to vanish. The animation is a sinoid interpolation. Fade Away Slot sets the time for the “slot updated” marker to disappear. The effect is only noticeable, if this value is smaller than Fade Away Speed.

Last but not least, you can control the color of this very marker via Selection Slot. But beware, the script will override the alpha channel (thus it’s opacity). If you are playing with the colors, have the alpha at 255. To match the in game color.

That’s all there is to it. If you defined all prefabs’ and handles’ data to the database, you now have an inventory.


## The Trigger Object Script
A game would not be any fun, if there is no interaction with the environment whatsoever. The TriggerObject script is one possibility to implement an interaction.

First create an Empty object, and give it a collider. The collider will later establish the area, from where it can be triggered. Once that is done, attach the ItemController/TriggerObject script. In the inspector, you can select the items id, that should be possessed by the player in order to trigger the object. A related prefab would be ItemUtils/_Trigger.

Now make your custom trigger a child to the object you want to trigger. In the script of the – now – parent, you want to target, make the class implement the TriggerObject.Action interface. If you are not sure how to do that, it works like an inheritance:

	public class MyScript : MonoBehaviour, TriggerObject.Action {...}

Your script must now implement the pure virtual, public function execute(). This is the function that will be called by the trigger object.


## Fine Tuning the Prefabs
In my great generosity I provided the prefab to the inventory. If you are lazy, and you should be, just replace the graphics, the size, color, opacity, and you save yourself some time.


## Change Log
No changes.