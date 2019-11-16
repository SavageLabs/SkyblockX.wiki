## Setting up the Minecraft Server
_Please have Java 8 installed on the server machine prior to starting this guide._
<details>
<summary>1. Download PaperSpigot from [PaperMC](https://papermc.io/downloads#Paper-1.14), vanilla spigot will also work, however, we recommend using PaperMC.</summary>
<br/>
Big bruh
</details> 
<details> 
<summary>2. Create a folder for your minecraft server, for this example we're gonna call it <code>minecraft-server</code>.</summary>
<br/>
Test
</details>
<details>
<summary>3. Copy the minecraft jar file you downloaded in step 1, and rename the file to <code>spigot.jar</code>.</summary>
<br/>
Test
</details> 
<details>
<summary>4. Navigate to the <code>minecraft-server</code> folder in commandline.<summary/>
<br/>
Test
</details> 
<details>
<summary>5. Run the command <code>java -jar spigot.jar</code>, the server should generate some files and then turn off.
<br/>
Test
</details> 
<details>
<summary>6. This should generate a file called <code>eula.txt</code>, open it, and change the value of eula to true.</summary>
<br/>
Test
</details>
<details>  
<summary>7. Run the command <code>java -jar spigot.jar</code> again, and the server should start successfully.</summary>
<br/>
Test
</details> 
<details>
<summary>8. Download the latest SkyblockX jar file from the <code>[releases](https://github.com/illyria-io/SkyblockX/releases)</code> section.</summary>
<br/>
Test
</details> 
<details>
<summary>9. Put this file from step 8 inside of the <code>plugins</code> folder inside of the <code>minecraft-server</code> folder.</summary>
<br/>
Test
</details>
<details> 
<summary> 10. Reload or restart the minecraft server.</summary>
<br/>
Test
</details> 

# Initial Setup

_Before you configure this plugin, SkyblockX uses `json` for it's config files instead of the `yml` files plugins traditionally use. If you are not familiar with this filetype I urge you to use a JSON supported editor,  you can use this [online editor like jsoneditoronline](https://jsoneditoronline.org/) or a [local one like VSCode](https://code.visualstudio.com/)._


### World Setup
When SkyblockX loads it creates the world it needs automatically. <br/>
This world is named `skyblockx` by default. <br/>
You can go into the `config.json` file found inside `/plugins/SkyblockX/` and change the setting `skyblockWorldName` to your desired value. <br/>
Be sure to turn the server off after, and delete the old world file to prevent cluttering your server with unused worlds. 

### Permissions
_You will need a permissions manager for this part, I recommend [LuckPerms](https://www.spigotmc.org/resources/luckperms-an-advanced-permissions-plugin.28140/) as it is the optimal permissions manager at the time of writing._

**Take Note:**
* SkyblockX automatically lists the permission required if an action is denied.
![This action requires the permission skyblockx.obsidiantolava](https://i.imgur.com/W5jpC2M.png)

**Authorize User**: 
* Run `/lp` and follow the setup guide it outputs if this is a fresh install. <br/>
* The latest version of LuckPerms is 4.4.1 at the time of writing and it requires you to run <br/> `/lp user SavageFactions permission set luckperms.* true`