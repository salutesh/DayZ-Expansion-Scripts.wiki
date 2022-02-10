Creating a custom openable/closable and/or lockable item has become very easy with Expansion 1.6.53.

# Simple examples

An example for a container item that can be opened/closed and will allow access to its inventory accordingly (we will be using an existing item as a base, the vanilla SeaChest, note that this also means there will be no open/close animation because the SeaChest doesn't have them):

config.cpp
```csharp
class CfgVehicles
{
	class SeaChest;
	class ExpansionOpenableChest: SeaChest
	{
		expansionIsOpenable = 1;
	};
};
```

ExpansionOpenableChest.c
```csharp
class ExpansionOpenableChest: SeaChest {};  //! Only the class needs to exist for the functionality to work
```

***

Another example using the SeaChest as base class, this time making the item lockable with the Expansion codelock:

config.cpp
```csharp
class CfgVehicles
{
	class SeaChest;
	class ExpansionLockableChest: SeaChest
	{
		attachments[] = {"Att_ExpansionCodeLock"};
	};
};
```

ExpansionLockableChest.c
```csharp
class ExpansionLockableChest: SeaChest {};  //! Only the class needs to exist for the functionality to work
```

***

And finally, a chest that can be opened/closed and is lockable with the Expansion codelock:

config.cpp
```csharp
class CfgVehicles
{
	class SeaChest;
	class ExpansionOpenableLockableChest: SeaChest
	{
		attachments[] = {"Att_ExpansionCodeLock"};
		expansionIsOpenable = 1;
	};
};
```

ExpansionOpenableLockableChest.c
```csharp
class ExpansionOpenableLockableChest: SeaChest {};  //! Only the class needs to exist for the functionality to work
```

Note that all three examples exist in Expansion as spawnable items.

As you can see, the scripting required is minimal. You can of course still add (e.g.) your custom animations when opening/closing in script.

# Advanced scripting

If you want certain actions to be only available when a player is aiming at a specific part of your custom item, you can use scripting to check for specific selections.

```csharp
class MyCustomOpenableLockableContainer: Container_Base
{
    override bool ExpansionCanOpen(string selection)
    {
        return selection == "my_custom_lid_selection";  //! Player can only open/close if looking at the lid
    }

    override bool ExpansionHasCodeLock(string selection)
    {
        return selection == "my_custom_codelock_selection";  //! Player can only interact with the attached codelock if looking at it
    }
}
```