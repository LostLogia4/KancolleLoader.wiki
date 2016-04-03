# About the Shipgraph
The information that is used by the KancolleLoader to load the character CG is encoded as a JSON array in [shipgraph.js](https://github.com/LostLogia4/KancolleLoader/blob/interface/data/shipgraph.js). As each update on Kancolle server generally alters the shipgraph, either by incremental version parameter (in case of seasonal CGs or voice lines) or addition of new shipgirls (usually during the seasonal events). In rare cases some of the existing shipgirl CGs would be renamed post-maintenance, causing the KancolleLoader to produce invalid CG links based onoutdated shipgraph.

In either case, the shipgraph has to be updated after every updates to ensure that the generated CG link would be of the latest version and thus be utilized by the game itself.

The ranking rewards updates for this requirement, as the ranking updates generally only introduces a new equipment. As the new equipment are introduced incrementally, the CurrentMaxEquip variable in item.js should be incremented by one for each new equipment introduced.

# Updating the Shipgraph

Recommended Applications
- Google Chrome
- Any text editor that can check JSON and Javascript syntax.
- Any text editor that can compare texts between versons, 

## Retrieve API master data
1. Open the developer's toolbar.
2. Start the game and wait for the title screen.
3. Click on Network Tab 
4. Type in `api_start2` in the search bar in developer's tool.
5. Select api_start2 in the name list
6. Click on the Preview tab with api_start2 selected.
7. Select the entire content (double click or ctrl+A) and copy (right click for option or ctrl+C)

## Filter API shipgraph
1. Click on Source Tab.
2. Click on Snippets Tab in the navigator.
3. Right click in the navigator bar and click New. (for first-timers)
4. Name it as api_master (optional)
5. Select api_master snippet and paste the master data there.
6. Click on the `{}` button at the bottom left of the text editor.
7. Copy and paste it in the source code editor of your choice. (recommended but optional)
8. Press Ctrl+F and enter `api_mst_shipgraph` as query
9. Select the entire JSON array. This step requires knowledge where the JSON array starts and ends.

## Update shipgraph.js
1. Create a new fork/branch of KancolleLoader. If you're already downloaded it, navigate to the local directory.
2. Go to [shipgraph.js](https://github.com/LostLogia4/KancolleLoader/blob/interface/data/shipgraph.js).
3. Click on the pencil button. (or open it with source code editor for local data)
4. Select the entire JSON array in shipgraph variable and overwrite it.
5. Click "Commit Changes" button.

Note:
* Make sure the first line is `var shipgraph = [{` while the last line is `}];` and no duplicate brackets.
* If you lacks confidence in updating the shipgraph, you can commit into the update-prep branch instead.

# Setting up the Next Expiry Date
Now that the shipgraph has been updated, the expiry date needed to be changed to reflect this.

The expiry date mechanism is implemented in KancolleLoader in order to prevent outdated shipgraph from being automatically loaded. Currently, it works by separating the interface and shipcg loading mechanics into a manual loading, but the upcoming categorized loading would implement it as pre-disabled checkbox options, with a bypass checkbox to re-enable it.

## Update maintenance.js
1. Go to [maintenance.js](https://github.com/LostLogia4/KancolleLoader/blob/interface/data/maintenance.js).
2. Click on the pencil button. (or open it with source code editor for local data)
3. Edit the expiryDate variable to the estimated next maintenance date (usually 2 weeks after current maintenance)

Note : 
* Preferred date format in KancolleLoader is `dd MM YYYY 11:00 GMT+0900`
 * MM is the month name in full (i.e. February instead of Feb).