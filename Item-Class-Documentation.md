# ItemInstance
Every item is composed of a prefab with an `ItemInstance` component, the Item and Item Body properties shouldn't and do not need to be set as they will be set in-game automatically.  
The prefab also requires a `GameObject` under it with a HandGizmo component, the game object's rotation and position will dictate the rotation and position of the player's hand.  
Aside from the prefab, an item needs an `Item` `ScriptableObject` with its `Item Object` property set to the prefab that contains the `ItemInstance` component.   

## Prefab
HandGizmo

## ItemInstanceData

## ItemInstanceDataHandler

## ItemInstancePackage

## ItemInstanceHandler

## ItemInstanceBehaviour
Inited from ItemInstance when it is created, sits on prefab  

## Item
Item's `ID`s are `byte`s, IDs `0 ~ 60` are used, thus I recommend leaving IDs `0 ~ 100/150` reserved for base game. If you are using ItemIDPatcher I suggest leaving IDs `0 ~ 255` reserved for the base game as IDs are modified by the patcher to use `int`, making it possible to leave the original range untouched.  
Items also use `PersistentID`s which are version 4 UUID strings. They are not particularly used in many places of the game, only used to check if an item exists in the `ItemDatabase`.  

For this library's intents and purposes, an `Item` doesn't need and shouldn't have their `ID` property defined, as they will be set once assigned with the library.  
  
  
Todo: ScriptableObject, can be created from W/Item / Display Name / Budget / Hold, alternative hold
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

# PickupHandler

## Pickup

## PickupSpawner

## RoundSpawnerTools
Spawns tools in patrol points, possible spawns assigned by populate, never used

## RoundArtifactSpawner
Spawns artifacts in patrol points, possible spawns assigned in prefab

## ArtifactSpawner

# ShopHandler

## ShopItem