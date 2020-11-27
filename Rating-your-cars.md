If your NR2003 path is correctly accepted, you will see all your installed carmods under the "Choose Series" dropdown box. Any roster files defined within the chosen series will show up under the "Choose Roster" dropdown box.

When you choose a series / roster combination, the program will scan that series folder and show all the carfiles according to the selected roster (default is "all"). Loading the cars can take a while, especially if you have a lot of carfiles in that folder.

Once you have cars showing up in the list, you're ready to start rating. On the right side, you will see the ratings box showing the same ratings categories as you would rate your games from within opponents manager in NR2003.

## Automatic Rating

The real strength of NRatings is of course to have your cars automatically rated according to real life racing data.

To do so, choose your series (and roster if needed) to list the cars you wish to rate. Then press the "Import Ratings from Real Life Data" button. You have to be connected to the Internet at this time, or you will not see any data !

You will be then be taken to a new screen, entitled "Get Ratings from Real-Life Data".

### Series and Seasons selection
* From the "Series" dropdown, select the real life series you want to get the ratings from. This should be in accordance to your chosen mod in the main screen.
* Select one or more seasons from the "Season" dropdown box. Notice how the grid below (B) gets populated with all the available races.

### Race selection
* Select one or more races by clicking the checkboxes next to them (or use the "Select All" or "Select None" buttons).
* Optionally, if you want to see the results of a given race, double click on the record. This will take you to a screen like below. If any loopdata or pitstop data is available for this race, the LoopData and PitStop Data buttons will be enabled accordingly.

### Formula selection

* Once you have selected the races you wanted to use, select a formula set from the dropdown list.
* Optionally, use the "Set Default" button to mark a formula as default. This formula will then be selected by default each time you enter this screen. As you choose a formula set, you will see a description below.
* There are also options associated with a formula set. The author of the formula set has defined the best values to use (defaults) but you can override them if you want by unchecking the "Default" option.
Those options are:
   * Use NR2003 tracktypes --> If checked, it will use the NR2003 tracktype definitions. There is a difference between how NASCAR defines tracktypes, and how NR2003 does. For instance, California Speedway is a superspeedway according to NASCAR.com, but a speedway according to NR2003. Tracktypes are used to determine tracktype-specific ratings. You can see the used tracktypes in the race selection (B) list.
    * Car mapping method
        * **By number and name**: real drivers will be mapped to your ingame drivers by using both their carnumber and their name. Most of the time this is what you'll want to use, as this mapping method best reflects the real world situation in terms of team/driver performance.
        * **By name only**: real drivers will be mapped to your ingame drivers according to their names only, not taking into account the car number. Choose this if you want to rate drivers not caring what car they've driven (some drivers race for different teams in the same season). Example: Kevin Conway drove the #92 and #66 in the same season, and you have these two carfiles in your game. Selecting this option will ensure that all cars (in the current mod) with driver name Kevin Conway will have the same ratings, regardless of the number.
        * **By number only**: real drivers will be mapped to your ingame drivers according to only the number, not taking into account the driver names. Choose this if you want to rate cars not caring which driver drove it. Example: car with number #92 was shared between two drivers during the course of a season. You have both carfiles in your mod (#92/DriverA and #92/DriverB). Selecting this option will ensure that both cars with number #92 have the same ratings, regardless of the driver.

### Variable inspection and ratings preview

"Variable Inspector" is particularly useful for formula developers. It will, independently from the chosen formula, give you an overview of the contents of all available formula variables, according to the chosen races. However, the fact that you've checked "Map drivers with name only" or not, has influence here. If you checked it, all carnumbers in following screen will be blank, and each driver will appear only once. If you did however NOT check it, the numbers will be used and drivers may appear more than once if they raced different carnumbers in those selected races.

The "Preview Ratings" button applies the chosen formula and formula-options to the selected races, and will give you a preview of the ratings that will be applied to your cars. For each section, it has the format "MIN - MAX"

### Option for roster-only

The last option you have, is to check the box "Do not calculate ratings, just select the drivers for creating a roster". When checked, the application will map the found drivers in the selected races to your game cars but will not apply ratings to them. Instead, it will only check their "selected" box from which you can then create a car roster to use ingame.

### Applying the ratings

Once you have selected all the desired options, just click Apply and the application will start rating your cars. Once this process is done, you will be taken back to the main screen where you will notice following things:
* The successfully mapped and rated drivers will show up in light blue, have the dropdown field "Maps to" filled in and the "selected" checkbox checked. If you chose only to map drivers and not rate them, the ratings will not have changed and the lines will not show up in light blue.
* Drivers/cars you have in your car list but which were not found in the database according to the races you chose, will remain in white and will not be mapped.
    * If for some reason a carfile did not get mapped correctly to its real-life counterpart (maybe due to a minor name mismatch between them), you can map it manually by selecting the right driver from the "Maps to" dropdown box.
* Drivers/cars which were found in the database according to your selection, but which could not be mapped to a driver in your car list, will be listed in the logbox on the bottom of the screen.

**IMPORTANT: Changes are NOT committed until you press the "Save Modified Cars" button.**