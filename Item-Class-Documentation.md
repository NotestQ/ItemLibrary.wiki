# ItemInstance
Every item is composed of a prefab with an `ItemInstance` component, the Item and Item Body properties shouldn't and do not need to be set as they will be set in-game automatically.   
The prefab also requires a `GameObject` under it with a `HandGizmo` component, the game object's rotation and position will dictate the rotation and position of the player's hand.   
Do not forget to include your `ItemInstanceBehaviour` component under your prefab.   
Aside from the prefab, an item needs an `Item` `ScriptableObject` with its `Item Object` property set to the prefab that contains the `ItemInstance` component.    

Its `InitItem` method is called every time an item is equipped or has their pickup created. `ItemInstance` aside from creating and holding almost every class under this header it handles item position and some RPCs for `Item`s.   

## ItemInstanceHandler
`ItemInstanceHandler` caches `ItemInstance`s with their GUID until they get destroyed, then allows you to register and call RPCs using the `ItemInstance`'s GUID.   

## ItemInstanceData
`ItemInstanceData` is created by the method calling PickupHandler.CreatePickup if it's the first time the Pickup is created.    
`ItemInstanceData` holds all of an item's data entries and is the serialization / deserialization master which will call your entries' respective serialization methods.   

## ItemInstanceDataHandler 
`ItemInstanceDataHandler ` caches `ItemInstanceData`s with their GUID until the `Pickup` gets disabled or `InventorySlot.ClearLocal` gets called (unsure what it does), then allows you to get any `ItemInstanceData` by their GUID.   

## ItemDataEntry
`ItemDataEntry`s are for persistent data you want to be synced with other players and kept on the item as it gets dropped. All the data gets serialized and deserialized the way you defined it.  
A "dirty" `ItemDataEntry` is an `ItemDataEntry` that is marked to be synced with other players.   

Once an `ItemInstanceBehaviour` `ConfigItem` method gets called, remember to `TryGetEntry` your `ItemDataEntry` as it could already be instantiated, otherwise add an `ItemDataEntry` to your `ItemInstanceData`.   

## ItemInstancePackage
Package to serialize, deserialize and send relevant data about an ItemInstance through an RPC.  

## ItemInstanceBehaviour
Its `ConfigItem` method is called every time `InitItem` is called.    
`MonoBehaviour` base class. Contains `ConfigItem` method that is called every time a Pickup is created, thus where you create/get your `ItemDataEntry`s and do other item specific behaviour.  

## Item
Item's `ID`s are `byte`s, IDs `0 ~ 60` are used, thus I recommend leaving IDs `0 ~ 100/150` reserved for base game. If you are using ItemIDPatcher I suggest leaving IDs `0 ~ 255` reserved for the base game as IDs are modified by the patcher to use `int`, making it possible to leave the original range untouched.   
Items also use `PersistentID`s which are version 4 UUID strings. They are not particularly used in many places of the game, only used to check if an item exists in the `ItemDatabase`.   

For this library's intents and purposes, an `Item` doesn't need and shouldn't have their `ID` property defined, as they will be set once assigned with the library.   
  
Alternative transforms are transforms that are used whenever a player holds the aim button or a player is being forced to aim.   
Items are ScriptableObjects that are created separate from their prefabs with their `ItemObject` property set to the prefab.    
`DisplayName` is used for the text when you hover over a Pickup and for displaying on the `Shop`.   

`BudgetCost` is the Artifact counterpart to `ToolBudgetCost`, both is how much it will cost from the game's spawn budget to spawn the Item. As of yet it is unknown to me the exact budgets and how high it goes.  

### Rarities
`ToolRarity` is used in `RoundSpawnerTools` and uses `Enum`s to dictate their rarity, `rarity` is used in `RoundArtifactSpawner` and uses `float`s instead  
The enums converts to normal rarity floats, which are as follows:  
- Always: 1000f  
- Super Common: 2f  
- More Common: 1.25f  
- Common: 1f  
- Less Common: .75f  
- Uncommon: .5f  
- Rare: .1f  
- Epic: .05f  
- Legendary: .025f  
- Mythic: .01f  

## ItemDatabase
Masterlist of all `Item`s, data in this database is used to communicate about `Item` `ScriptableObject`s. To add an item you need to add it to the `SingletonAsset<ItemDatabase>.Instance.Objects` list.  

This library handles adding to the database for you.  

# PickupHandler
Handles creation, instantiation and registering of Pickups at given positions, rotations, and optionally velocity and angular velocity.  
They take itemIDs to create the correct prefab and a pre-existing/new ItemInstanceData, depending if the item already existed or was just created. (e.g. bought vs. thrown)  

## Pickup
Handles initial setting up of an item and its existence as an interactable physics object, such as creating its physics prefab (`PlayerItems.Equip` handles equipping prefab creation), displaying outlines and display names, calling `InitItem` and etc...  
When an item is picked up, it and its `Pickup` is destroyed and the `ItemInstanceData` is removed, it is then added again after it is added to the slot.  

## PickupSpawner
Spawns a `Pickup` wherever the `PickupSpawner` is positioned. One needs to be created for every item type to spawn.  

## RoundSpawnerTools
Spawns tools in patrol points, possible spawns assigned by populate, never used. 

## RoundArtifactSpawner
Spawns artifacts in patrol points, possible spawns assigned in prefab.  

## ArtifactSpawner
Instantiates the artifacts/tools requested from the above `RoundSpawner`s. Further purpose is unknown to me as of yet.  

# ShopHandler
Adds Item IDs to a list then passes it to the drone when a purchase is completed. ShopItems are sorted by price. There is a maximum of 255 shop categories.   The category an item is added to depends on the category the `Item` has set.  

This library has options for creation of categories and handles multiple pages, so creating multiple categories (e.g. Emote1 & Emote2) should be unnecessary. After creating a category, if you wish your Item to appear in it it'd need to be set at runtime.  

## ShopItem
Created and added to an `ItemsForSale` dictionary (given the item in the object list is marked as purchasable) when the `ShopHandler`'s `InitShop` method is ran, usually when the game starts or someone joins the room.  
Holds a localized display name, the corresponding `Item`'s ID, the `Item` class, the quantity on sale and their price.  