[Return to the summary](https://github.com/salutesh/DayZ-Expansion-Scripts/wiki/%5BServer-Hosting%5D-Server-settings/)

***

### `"m_Version"`
Integer.

Contains the current setting version number, **never** change this value unless you _really_ know what you are doing as it's used internally for automatic conversion of old settings whenever we change something.

### `"AccuracyMin"`
Float. Minimum accuracy of the AI (0.0-1.0)

This setting can be overridden in each patrols themselves.

### `"AccuracyMax"`
Float. Maxium accuracy of the AI (0.0-1.0)

This setting can be overridden in each patrols themselves.

### `"ThreatDistanceLimit"`
Float. Maximum distance the AI is allowed to calculate a potential target as a threat.

This setting can be overridden in each patrols themselves.

### `"DamageMultiplier"`
Float. Maximum distance the AI is allowed to calculate a potential target as a threat. (0.0-2.0) 

This setting can be overridden in each patrols themselves.

### `"Admins"`
TStringArray. A list of steam id in quotes to allow access to a debug menu for AI

You will need to give your [SteamID64](https://www.steamidfinder.com/) to make yourself admin

```json
"Admins":["76561198959715227"]
```

### `"MaximumDynamicPatrols"`
Integer. How many patrols are allowed to exist at once

- -1 = No limit

### `"Vaulting"`
Boolean.

- 0 = AI wont vault
- 1 = AI can vault over objects

### `"Manners"`
Boolean.

- 0 = AI wont taunt
- 1 = AI will taunt the target after killing it

### `"CanRecruitGuards"`
Boolean.

- 0 = Guards cannot be recruited
- 1 = Players can recruit Guards

### `"PlayerFactions"`
TStringArray. A list of Factions in quotes. One of this listed factions will be randomly assigned to new players

More info at [https://github.com/salutesh/DayZ-Expansion-Scripts/wiki/%5BServer-Hosting%5D-How-to-assign-a-player-to-a-faction](https://github.com/salutesh/DayZ-Expansion-Scripts/wiki/%5BServer-Hosting%5D-How-to-assign-a-player-to-a-faction)

# Example file

Not yet available