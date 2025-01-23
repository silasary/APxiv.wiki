## Requirements
* Archipelago software (https://github.com/ArchipelagoMW/Archipelago/releases).  This is needed to generate the seed
* FFXIV APWorld (https://github.com/silasary/APxiv/releases/latest/download/ffxiv.apworld)
* A copy of the full game (Any Platform), and a character with everything unlocked (or at least unlockable)
* (Optional): Dalamud Archipelago plugin

## Generating a seed
This is a simplified version of the [guide](https://archipelago.gg/tutorial/Archipelago/setup/en#generating-a-game) provided on the Archipelago website.  Follow that if you need further explanation (Note: The Archipelago website cannot generate FFXIV, you must follow the "Local Generation" instructions.)

1. Open the Archipelago Launcher
2. Click "Generate Template Options"
  * After a couple seconds, a folder full of YAML files will open
3. Find one of "Final Fantasy XIV.yaml" or "Manual_FFXIV_Silasary.yaml"
  * If you wish to use the Manual Client, you **must** use the Manual yaml.  The Dalamud plugin can connect to both.
4. Copy the template yaml to the "Players" folder, and edit the settings to your liking.
  * If playing a multiworld with other players/games, either send this yaml to the host, or (if you're the host) collect the other player's yamls
5. Back in the Launcher, click Generate.  
6. Go to Archipelago's Output folder
7. Upload that zip file to [AP's website](https://archipelago.gg/uploads) to host a room
8. Connect to the room with either the Manual Client and/or Dalamud Plugin, and have fun!