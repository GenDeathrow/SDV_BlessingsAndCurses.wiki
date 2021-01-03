# Actions
| Type | Parameters| Info | 
| --- | ---| --- |
| `"heal_player"` | `"heal": "10"` Amount of health to add or remove from player | Updates players health bar |
| `"give_stamina"` | `"amt": "10"` Amount of Stamina to add or remove from player | Updates the players stamina bar|
| `"give_money"` | `"amt": "10"` Amount of Money to add or subtract from player | Add or remove money from player |
| `"spawn"` | `"mob": "slime"` mob spawn type based on string id. List of NPC Ids Below  `"amt": "1"` amount of mobs to spawn | Spawn npm monsters or junimos |
| `"buff"` | `"buffType": "greenthumb"` Add buffs via string id. List of Buff Ids Below | Apply buff to player from my custom daily buffs |
| `"custom_buff"` | View Parameters Below | Creates a Custom Buff. |


## List of NPC Mobs
\* More will be added

| id | NPC |
| --- | --- |
| `"slime"` | Small Slime |
| `"big_slime"` | Big Slime |
| `"bug"` | Bug |
| `"fly"` | Fly |
| `"bat"` | Bat |
| `"crab"` | Crab |

## Custom Buff Parameters 

| Parameter | Type | Info | |
| --- | ---| --- | --- |
| `"id"` | String | uuid for the buff. lowercase no spaces. | `[Required]` |
| `"name"` | String | Display name in-game. | `[Required]` |
| `"short_description"` | String | In-game Description. | `[Required]` |
| `"duration"` | int | Duration of Buff in secs. | `[Optional]` |
| `"farming"` | Int | Affects skill with positive or negative number. | `[Optional]` |
| `"fishing"` | Int | Affects skill with positive or negative number. | `[Optional]` |
| `"attack"` | Int | Affects skill with positive or negative number. | `[Optional]` |
| `"defense"` | Int | Affects skill with positive or negative number. | `[Optional]` |
| `"foraging"` | Int | Affects skill with positive or negative number. | `[Optional]` |
| `"max_stamina"` | Int | Affects skill with positive or negative number. | `[Optional]` |
| `"speed"` | Int | Affects skill with positive or negative number. | `[Optional]` |
| `"luck"` | Int | Affects skill with positive or negative number. | `[Optional]` |
| `"mining"` | Int | Affects skill with positive or negative number. | `[Optional]` |
| `"magnetic_radius"` | Int | Affects skill with positive or negative number. | `[Optional]` |
| `"glowing"` | Int | `"1"` = true / `"0"` = false  | `[Optional]` |
| `"glowing_color"` | Int | Affects skill with positive or negative number. | `[Optional]` |



## Current Glowing Colors
| Colors |
| --- | 
| MediumBlue | 
| MediumOrchid | 
| MediumPurple | 
| MediumSeaGreen | 
| MediumSlateBlue | 
| MediumSpringGreen | 
| MediumTurquoise | 
| MediumVioletRed | 
| MistyRose | 
| MintCream | 
| MediumAquamarine | 
| Moccasin | 
| NavajoWhite | 
| Navy | 
| OldLace | 
| Olive | 
| MidnightBlue | 
| Maroon | 
| LimeGreen | 
| Linen | 
| LemonChiffon | 
| LightBlue | 
| LightCoral | 
| LightCyan | 
| LightGoldenrodYellow | 
| LightGreen | 
| LightGray | 
| Magenta | 
| LightPink | 
| LightSeaGreen | 
| LightSkyBlue | 
| LightSlateGray | 
| LightSteelBlue | 
| LightYellow | 
| Lime | 
| OliveDrab | 
| LightSalmon | 
| Orange | 
| PaleGoldenrod | 
| Orchid | 
| Silver | 
| SkyBlue | 
| SlateBlue | 
| SlateGray | 
| Snow | 
| SpringGreen | 
| SteelBlue | 
| Sienna | 
| Tan | 
| Thistle | 
| Tomato | 
| Turquoise | 
| Violet | 
| Wheat | 
| White | 
| WhiteSmoke | 
| Teal | 
| OrangeRed | 
| SeaShell | 
| SandyBrown | 
| LawnGreen | 
| PaleGreen | 
| PaleTurquoise | 
| PaleVioletRed | 
| PapayaWhip | 
| PeachPuff | 
| Peru | 
| SeaGreen | 
| Pink | 
| PowderBlue | 
| Purple | 
| Red | 
| RosyBrown | 
| RoyalBlue | 
| SaddleBrown | 
| Salmon | 
| Plum | 
| LavenderBlush | 
| Ivory | 
| Khaki | 
| DarkGreen | 
| DarkGray | 
| DarkGoldenrod | 
| DarkCyan | 
| DarkBlue | 
| Cyan | 
| Lavender | 
| Cornsilk | 
| CornflowerBlue | 
| Coral | 
| Chocolate | 
| Chartreuse | 
| CadetBlue | 
| BurlyWood | 
| Brown | 
| BlueViolet | 
| Blue | 
| BlanchedAlmond | 
| Black | 
| Bisque | 
| Beige | 
| Azure | 
| Aquamarine | 
| Aqua | 
| AntiqueWhite | 
| AliceBlue | 
| Transparent | 
| DarkKhaki | 
| DarkMagenta | 
| Crimson | 
| DarkOrange | 
| Yellow | 
| Indigo | 
| IndianRed | 
| HotPink | 
| DarkOliveGreen | 
| GreenYellow | 
| Green | 
| Gray | 
| Goldenrod | 
| Gold | 
| GhostWhite | 
| Gainsboro | 
| Fuchsia | 
| ForestGreen | 
| Honeydew | 
| Firebrick | 
| FloralWhite | 
| DarkOrchid | 
| DarkRed | 
| DarkSalmon | 
| DarkSeaGreen | 
| DarkSlateBlue | 
| YellowGreen | 
| DarkTurquoise | 
| DarkViolet | 
| DeepPink | 
| DeepSkyBlue | 
| DimGray | 
| DarkSlateGray | 
| DodgerBlue | 
