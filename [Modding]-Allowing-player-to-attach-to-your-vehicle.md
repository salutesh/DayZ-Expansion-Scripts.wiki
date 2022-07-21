In your vehiclename.c add the following :
```c
	#ifdef EXPANSIONMODVEHICLE
	// Do you want the player to stay attached to the vehicle when leaving his seat ?
	// You can specify what seat should allow this behaviour
	override bool LeavingSeatDoesAttachment( int posIdx )
	{
		return false;
	}
	#endif
```
Here is an example from our UAZ car !

![CanObjectAttach example](https://i.imgur.com/JoSRgNm.png)