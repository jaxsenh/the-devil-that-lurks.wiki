This is a general overview into how all the objects in the game work. It covers what variables objects have and a few functions if the object's functionality is fully implemented.

# Client
## Level
Defined in `level/level.py`. All Levels inherit from this class.

### Variables
| Variable Name | Type | What it Contains |
|---|---|---|
| multifiles | Array | Array of strings of multifiles in the `mf/` directory to include. |
| name | String | The name of the level |
| father | Father (`father.py`) | A reference to the client's Father object |
| actors | Dictionary | A dictionary containing all of the level's actors |
| lights | Dictionary | A dictionary containing all of the level's lights |
| sprites | Dictionary | A dictionary containing all of the level's sprites |
| gui | Dictionary | A dictionary containing all of the level's GUI elements |
| images | Dictionary | A dictionary containing all of the level's images |
| text_nodepaths | Dictionary | A dictionary containing all of the level's Text NodePaths |
| text | Dictionary | A dictionary containing all of the level's Text |
| timer | Timer (`objects/timer.py`) | A reference to the level's Timer, if it has one |

A lot of these variables are dictionaries so if you need to target an object after its creation, you can do so by going to the corresponding dictionary and asking for the name you gave it.

### Functions
`create()` - Called to load a Level

`destroy()` - Called to fully destroy a Level and make sure it leaves behind no garbage.

## Timer
Defined in `objects/timer.py`.

### Variables

| Variable Name | Type | What it Contains |
|---|---|---|
| style | Integer | What style to display. There are three currently: Sun (0), Moon (1), and Gun (2). |
| egg | Model | The model obtained from `mf/timer.mf/timer.egg` |
| interval | Interval | The interval ran to animate the timer |
| types | Dictionary | Dictionary containing all possible styles and their corresponding creation function. This is declared at the bottom of the file, so it's kind of easy to miss. |

### Functions
`run_interval(Float)` - Called by all Timers, no matter the styling. It runs calculates the animation using just the float from 0 to 1.

`annihilate()` - Destroys this Timer & ensures no Garbage.

## Entry
Defined in `objects/entry.py`. Creates a DirectEntry but sets up a few things so you don't have to do them every time you create a DirectEntry.

### Variables
| Variable Name | Type | What it Contains |
|---|---|---|
| placeholder | String | Text to put upon init or if client clears the box & clicks away |
| on_enter | Function | What function to call upon the client submitting |
| entry | DirectEntry | The base DirectEntry component |

### Functions
`destroy()` - Destroys this Entry & ensures no Garbage.

## Alert
Defined in `objects/alert.py`. Creates a stylized OK Dialog. Uses codes from `communication/codes.py` and checks for the corresponding localization in `localization/__.py` where __ is the language.

### Variables
| Variable Name | Type | What it Contains |
|---|---|---|
| bg_frame | DirectFrame | A clear frame that blankets over the entire screen to capture mouse clicks and make sure the player doesn't click through the alert |
| frame | DirectFrame | The visible frame |
| text | OnscreenText | The text to display (Typically, the Error) |
| button | DirectButton | The button to close the prompt |

### Functions
`destroy()` - Destroys the Alert & ensures no Garbage.

# Server

## Game
Defined in `objects/game.py`.

### Variables
| Variable Name | Type | What it Contains |
|----------|-----|------------------|
| gid | Integer | The game's unique ID |
| msgr | Messager (`communications/messager.py`) | A Messager Object |
| open | Boolean | If this game is open for anyone to join |
| started | Boolean | If this game has started yet.|
| day | Boolean | If it's day |
| day_count | Integer | The day number that the game is on |
| red_room | Integer | The room in which someone died in the previous night. |
| killer | Integer | The Local ID of the Killer player |
| players | Array | Contains all the Player objects in the game |

## Player
Defined in `objects/player.py`

### Variables
| Variable Name | Type | What it Contains |
|----------|-----|------------------|
| voted_to_start | Boolean | Has this player voted to start the game? |
| room | Integer | The room that this player is/was in |
| blocking | Integer | Is the player defending themselves tonight? |
| pid | Integer | The Player's unique ID |
| alive | Boolean | Is the player alive? |
| ai | Boolean | Is the player an AI? |
| local_id | Integer | The player's Local ID |
| name | String | The player's name |
| wants_to_kill | Boolean | Does the player want to kill tonight? |

### Functions
`random_name()` - Selects a random name for the player using the list of names in `names.py`

`random_room()` - Selects a random room for the player