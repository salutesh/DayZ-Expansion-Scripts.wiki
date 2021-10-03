![Server Info tab](https://i.imgur.com/OsQFusx.png)

## Where do you need to go ?

Go to `DayZServer\ServerProfile (or config)\ExpansionMod\Settings` and open the `BookSettings.json`

![Expansion Server Settings Path](https://i.imgur.com/yKiftOu.png)

Inside this file you should have something similar like the following lines:

![Expansion Server Book Settings File](https://i.imgur.com/2s4yUtE.png)

## How does it work ?

```json
"Descriptions": [
    {
        "CategoryName": "My First Category",
        "Descriptions": [
            {
                "DescriptionText": "My first paragraph !"
            },
            {
                "DescriptionText": "And my second paragraph :)"
            }
        ]
    },
    {
        "CategoryName": "My Second Category",
        "Descriptions": [
            {
                "DescriptionText": "And this paragraph is in a new category"
            }
        ]
    }
]
```
**REMOVE** the `,` from `},` at the last DescriptionText and Descriptions entry.


### `"Descriptions"`
Array. A list of description categories.

### `"Descriptions"` -> `"CategoryName"`
String. The title of this category.

### `"Descriptions"` -> `"Descriptions"`
Array. A list of description for this category

### `"Descriptions"` -> `"Descriptions"` -> `"DescriptionText"`
String. This is where you will write your paragraph.