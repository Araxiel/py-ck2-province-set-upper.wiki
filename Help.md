##### Table of Contents  
|  Table of Contents    |
|-----------------------|
| [Set Up](#set-up)   |
| [The Tool](#the-tool) |
| [Export](#export)     |
| [Usage](#usage)       |

## Set Up
Everything is pretty self-explanatory. Create a `.csv` file with the following pattern:
```
Carcossa;Carcossa;Arkham;Rylhe;Stratham;x;
Miskatonic;Arkhem;Salem;Ipswich;Kingsport;Beverly;x;
Stormfalls;Stormfalls;Hightown;Caldera;Johnslanding;Baymarket;x;
Smallvillage;Stevenbay;Sometown;Lastfarm;x;
```
The first entry is the name of the county, every subsequent entry is the individual baronies, the x marks the end.
The best way is to have a separate excel spreadsheet for the project with all the important information, an example can be seen [here](https://github.com/Araxiel/CK2-Lantisa/blob/v0.0.2/Lantisa/map/Provinces.xlsx) or [here](https://github.com/JonStryker/Witcher/blob/master/MOD/Witcher/map/provinceDef.xls).

_Hint: The `.csv` is case-sensitive. I highly recommend to use capital letters or else the localisation looks weird, but you don't have to._

### The Tool
Start the tool with **ProvinceSetUpper.py**. Once opened, simply load the `.csv` file and adjust the settings as needed:
#### Settings
- Start ID: The ID of the first province in the list.
- Religion, Culture, Terrain: The religion/culture/terrain all provinces will share. 
- Is Tribal: If unchecked, will create Castle/City/Temple. If checked, will only create a Tribal holding and leave the rest empty.
- RGB Base: The base colour all titles should share. Every title will slightly deviate from this base colour. So, if the RGB Base is set to something like `(255, 60, 0)` all titles will have some slightly different shade of red.

_Hint: The settings are not case sensitive and will always create lower case outputs since that's what CK2 uses. And just for the record, yes you can and are intended to write in your custom culture/religion._
### Export
Once everything is set, just click on Write, and all the appropriate files will populated the output folder (will be created when).
### Usage
Now that all the files exist, simply move them over into your mod.
- The `history/` files can be moved over as-is.
- The contents of the `localisation`, `landed_titles` and `province_setup` should be copied into their relative files.

While you can play with all the created files, they should be seen as a foundation and further refinement should be done by hand.