# User Individual Settings
* **/trigger mmo_help** - Displays list of helpful mmo commands.
* **/trigger mmo_menu** - Displays a list a menu of options such as, "[Help], [Statistics], [Settings], [Gamerules]"
* **/trigger mmo_stats** - Displays a list of players experience for each skill set.
* **/trigger mmo_user_setting** - Displays a list of settings for user to enable such as, "[Sounds], [Hunter], [Mining], [Exp]"

### **Users Settings**
* **/trigger mmo_user_setting** — Displays a list of settings to edit individally.
* **/trigger sound_settings** — Enables / Disables hearing MMO Sounds.
* **/trigger hunter_settings** — Enables / Disables If your hunter level is 10 or more, mobs will glow around you in a radius.
* **/trigger mining_settings** — Enables / Disables If your mining level is 30 or more, smelt mining which turns certain ores into ingots.
* **/trigger vein_settings** — Enables / Disables If your mining level is 50, or woodcutting level 30! mines veins of ores or chops down trees!
* **/trigger agility_settings** — Enables / Disables If agility level is 10 or more, Allows the player to have speed.
* **/trigger exp_settings** — Enables / Disables displaying a EXP bar above the users hotbar for experience in each skills.


## Server Operator Settings:
* /function mmo:commands/mmo_gamerules

# **Gamerules**
When disabling skills it will disable **Loot, and Effects** from that skill and reset it to default vanilla.

* **Attack**, Enabled by default
<br>Grants players strength at level 10.

* **Defense**, Enabled by default: 
<br>Grants players resistance at level 20.

* **Cooking**, Enabled by default: 
<br>Grants players effects and recipes to unlock.

* **Excavation**, Enabled by default: 
<br>Grants players find loot while excavating.

* **Farming**, Enabled by default: 
<br>Grants no effects nor, loot.

* **Fishing**, Enabled by default: 
<br>Grants no effects nor, loot.

* **Hunter**, Enabled by default: 
<br>Grants players glow effect at level 10.

* **Mining**, Enabled by default: 
<br>Grants players haste at level 10 and many more.

* **Woodcutting**, Enabled by default: 
<br>Grants players haste at level 10.

* **Hitpoints**, Enabled by default:
<br>Sets players HP to 3 hearts. When disabled, sets players HP to 10 hearts.

## Disabling 3 heart mode Difficulity:

1. **/trigger mmo_menu**
2. Select [​gamerules]
3. Select [​Next]
4. Click **[​Disable Skill]** for **Hitpoints** and it shall fix it.
