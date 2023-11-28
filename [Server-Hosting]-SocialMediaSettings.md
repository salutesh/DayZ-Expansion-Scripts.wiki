[Return to the summary](https://github.com/salutesh/DayZ-Expansion-Scripts/wiki/%5BServer-Hosting%5D-Server-settings/)

***

### `"m_Version"`
Integer.

Contains the current setting version number, **never** change this value unless you _really_ know what you are doing as it's used internally for automatic conversion of old settings whenever we change something.

### `"NewsFeedTexts"`
Array. A list of short headlines in the pause menu with a title and short text for each of them

```json
        {
            "m_Title": "My Awesome Title Feed !",
            "m_Text": "Because this is an example I can write anything. Please send help, they forgot to feed me again"
        }
```

### `"NewsFeedTexts"` -> `"m_Title"`
String. The title of the feed

### `"NewsFeedTexts"` -> `"m_Text"`
String. A short description bellow the title of the feed

### `"NewsFeedLinks"`
Array. A list of all the social links like discord, steam, twitter, facebook and so on.

```json
        {
            "m_Label": "My Name Here",
            "m_Icon": "set:expansion_iconset image:icon_steam",
            "m_URL": "https://google.com"
        }
```

### `"NewsFeedLinks"` -> `"m_Label"`
String. The name displayed next to the icon

### `"NewsFeedLinks"` -> `"m_Icon"`
String. The icon to display (edds or paa)

### `"NewsFeedLinks"` -> `"m_URL"`
String. The link to redirect the user

# Raw file

https://github.com/ExpansionModTeam/DayZ-Expansion-Settings/blob/master/Profile/Settings/SocialMediaSettings.json