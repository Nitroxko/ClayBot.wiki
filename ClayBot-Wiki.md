# [6.21] "NEW" ClayBot v1.7.1 (Auto Queue for ARAM)

ClayBot automatically queues ARAM for you!

## Features
* Auto-queues ARAM for you, infinitely!
* Global keyboard hook! Press ESC anytime to quit the bot and press F12 to temporarily pause the bot and bring up configuration menu.
* Configuration menu UI!
* Supports both high and low resolutions!
* Recognizes these Regions and Languages:
  * North America
  * EU West (English)
  * EU Nordic & East (English)
  * Latin America North
  * Latin America South
  * Brazil
  * Russia
  * Turkey
  * Oceania
* Finite State Machine that automatically recovers from following invalid states:
  * Invalid login name/password
  * Network disconnect (Patcher and Client)
  * LoL patcher downloading patches
  * Handles join queue failure (when previous queue was declined)
  * Handles LeaverBuster Warning (types "I Agree") as well as waiting on a low priority queue.
  * Handles reconnecting if account got disconnected during the game.
  * Handles Bugsplat.
  * Timeouts on unknown state to automatically recover.