[![ExpansionSample-LoadingScreen](https://steamuserimages-a.akamaihd.net/ugc/1284039142817792009/810FC4F940938729C815A2051A12CE3CAD65AB53/)](https://github.com/LieutenantMaster/DayZ-Expansion-LoadingScreen-Sample/)

Click on the picture to be redirected on our sample flag textures mod.

# DISCLAIMER !

We are not going to teach you how to create a mod or convert to paa. Youtube already have enough tutorials for this !

## Contents

- [Config.cpp](#configcpp)

- [LoadingScreens.c](#loadingscreensc)

- [CustomMessages.json](#custommessagesjson)

- [Converting your image to edds](#converting-your-image-to-edds)

You will need to setup a mod with the usual **config.cpp** for a basic mod. All the files we will create will need to add new flags.

The hierarchy of the mod we have provided looks like this.

![Hierachy mod](https://i.imgur.com/zMt9kAX.png)

## Config.cpp
```cpp
class CfgPatches
{
    class MyModName
    {
        units[]={};
        weapons[]={};
        requiredVersion=0.1;
        requiredAddons[]=
        {
            "DayZExpansion_Scripts"
        };
    };
};
class CfgMods
{
    class MyModName
    {
        dir="MyModName";
        picture="";
        action="";
        hideName=1;
        hidePicture=1;
        name="MyModName";
        credits="MyName";
        author="MyName";
        authorID="0";
        version="1.0";
        extra=0;
        type="mod";
        dependencies[]=
        {
            "Game"
        };
        class defs
        {
            class gameScriptModule
            {
                value="";
                files[]=
                {
                    "MyModName/Scripts/3_Game"
                };
            };
        };
    };
};
```
## LoadingScreens.c
```c
const string LOADING_SCREENS_PATH = "MyModName/data/CustomLoading";
const int LOADING_SCREENS_COUNT = 3; //! The amount of pictures for the loading screen starting from 1

//! Remove this code if you want to use the expansion loading messages and not your own messages
const string LOADING_MESSAGES_PATH = "MyModName/data/CustomMessages.json";
 
modded class LoadingScreen 
{
	//! Remove this code if you want to use the expansion loading messages and not your own messages
	protected autoptr array< ref ExpansionLoadingScreenMessageData > m_MessageJson;

	void LoadingScreen(DayZGame game)
	{
		//! Remove this code if you want to use the expansion loading messages and not your own messages
		JsonFileLoader< ref array< ref ExpansionLoadingScreenMessageData > >.JsonLoadFile( LOADING_MESSAGES_PATH, m_MessageJson );
	};

	override void Show()
	{
		m_Backgrounds.Clear(); //! Remove me if you also want to see the expansion loading screens
		for (int i = 1; i <= LOADING_SCREENS_COUNT; i++) {
			m_Backgrounds.Insert(new ExpansionLoadingScreenBackground(LOADING_SCREENS_PATH + i + ".edds"));
		}

		//! Remove this code if you want to use the expansion loading messages and not your own messages
		if ( m_MessageJson )
		{
			m_MessageRest = m_MessageJson.GetRandomElement();

			m_LoadingMessage.SetText( m_MessageRest.message );
			m_LoadingMessageAuthor.SetText( "#STR_EXPANSION_LOADING_MSG_SUBMITTEDBY" + " " + m_MessageRest.submitter );
		}
		//! Remove this code if you want to use the expansion loading messages and not your own messages
		
		super.Show();
	};
};
 
modded class LoginQueueBase 
{
	void LoginQueueBase()
	{
		m_Backgrounds.Clear(); //! Remove me if you also want to see the expansion loading screens
		for (int i = 1; i <= LOADING_SCREENS_COUNT; i++) {
			m_Backgrounds.Insert(new ExpansionLoadingScreenBackground(LOADING_SCREENS_PATH + i + ".edds"));
		}
	};
};
 
modded class LoginTimeBase 
{
	void LoginTimeBase()
	{
		m_Backgrounds.Clear(); //! Remove me if you also want to see the expansion loading screens
		for (int i = 1; i <= LOADING_SCREENS_COUNT; i++) {
			m_Backgrounds.Insert(new ExpansionLoadingScreenBackground(LOADING_SCREENS_PATH + i + ".edds"));
		}
	};
};
```

### Change this to the path of your edds files + file names sans the number. Loading Screens must be named "CustomLoading1.edds", "CustomLoading2.edds", etc 
```c
const string LOADING_SCREENS_PATH = "MyModName/data/CustomLoading";
```
### The Amount of loading screens you are adding
```c
const int LOADING_SCREENS_COUNT = 2;
```
### If you want to use your own loading screen images and the images from expansion. Remove all lines referencing
```c
m_Backgrounds.Clear();
```

## CustomMessages.json
```json
[
    {
        "message": "My First message !",
        "submitter": "Player One"
    },
    {
        "message": "My Second AWESOME message",
        "submitter": "StarKiller"
    },
    {
        "message": "Okey this time I will nail it !",
        "submitter": "This guy"
    }
]
```
### Change this to the path of your json file.
```c
const string LOADING_MESSAGES_PATH = "MyModName/data/CustomMessages.json";
```

### If you don't want to use custom loading messages. Remove the follwing lines
```c
if ( m_MessageJson )
{
	m_MessageRest = m_MessageJson.GetRandomElement();

	m_LoadingMessage.SetText( m_MessageRest.message );
	m_LoadingMessageAuthor.SetText( "#STR_EXPANSION_LOADING_MSG_SUBMITTEDBY" + " " + m_MessageRest.submitter );
}
```

## Converting your image to edds

Use Workbench (from dayz tools) to convert .tga files to .edds. Simply add the .tga files to the dir you wish, right click, and "Register Resource and import"