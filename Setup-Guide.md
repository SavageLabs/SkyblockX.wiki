## Setting up the Minecraft Server
_Please have Java 8 installed on the server machine prior to starting this guide._
<details>
<summary>Download PaperSpigot from <a href ="https://papermc.io/downloads">PaperMC</a>, vanilla spigot will also work, however, we recommend
    using PaperMC. 
</summary>
<br/>
<img src = "./stepOne.png"/>
</details> 
<details> 
<summary>Create a folder for your minecraft server, for this example we're gonna call it <code>minecraft-server</code>.</summary>
<br/>
<img src = "./stepTwo.png"/>    
</details>
<details>
<summary>Copy the minecraft jar file you downloaded in step 1, and rename the file to <code>spigot.jar</code>.</summary>
<br/>
Note:paper-226 could be any number so it is paper-###
<img src = "./stepThreePartOne.png"/>
<img src = "./stepThreePartTwo.png"/>
</details> 
<details>
<summary>Navigate to the <code>minecraft-server</code> folder in commandline.</summary>
<br/>
Step One
Important: Mac/Linux users use terminal, while Windows users use Windows Powershell:
<img src = "stepFourPartOne.png"/>
Step Two
<img src = "stepFourPartTwo.png"/>
In case if you can't find the folder. Check if it is in the intended directory.
<img src = "stepFourPartThree.png"/>
If you can't find the folder. Check and make sure it is in the intended directory!
</details> 
<details>
<summary>Run the command <code>java -jar spigot.jar</code>, the server should generate some files and then turn off.</summary>
<br/>
<img src = "stepFive.png"/>

In case of an error such as this:
<img src = "stepFiveError.png"/>
Check if your file name is correct!
</details> 
<details>
<summary>This should generate a file called <code>eula.txt</code>, open it, and change the value of eula to true.</summary>
<br/>
<img src = "stepSix.png"/>
</details>
<details>  
<summary>Run the command <code>java -jar spigot.jar</code> again, and the server should start successfully.</summary>
<br/>
Note: This is the step that determines if you did step 1-6 correctly.
If this step fails to work, I recommend rereading steps 1-6 and pay attention
to the details you put.
<img src = "stepSeven.png"/>
Once you got this down, it should be easy to reach the end.
</details> 
<details>
<summary>Download the latest SkyblockX jar file from the <a href ="https://github.com/illyria-io/SkyblockX/releases"<code>releases</code></a> section.</summary>
<br/>
Test
</details> 
<details>
<summary>Put this file from step 8 inside of the <code>plugins</code> folder inside of the <code>minecraft-server</code> folder.</summary>
<br/>
Test
</details>
<details> 
<summary>Reload or restart the minecraft server.</summary>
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
_You will need a permissions manager for this part, I recommend [LuckPerms](https://www.spigotmc.org/resources/luckperms-an-advanced-permissions-plugin.28140/) as it is the most popular permissions manager at the time of writing._

**Take Note:**
SkyblockX automatically lists the permission required if an action is denied.
![This action requires the permission skyblockx.obsidiantolava](https://i.imgur.com/W5jpC2M.png)

**Authorize User**: 
<details>
<summary>Run <code>/lp</code> and follow the setup guide it outputs if this is a fresh install.</summary> 
<br/>
The latest version of LuckPerms is 4.4.1 at the time of writing and it requires you to run <br/> <code>/lp user SavageFactions permission set luckperms.* true</code>.<br/>
<i>If you're using an alternate permissions manager follow its respective setup guide.</i>
</details>

**Adding Permissions to `default` group**: <br/>
_The default command to set a permission for the default group in LuckPerms is `/lp group default permission <permission.node>`, with `<permission.node>` being the permission node._

Due to the plugin listing missing permissions, from here you can simply de-op your self and try different actions like `/is create`.<br/>
![`[!] This command requires the permission skyblockx.create`](https://i.imgur.com/gYQrOZX.png) <br/>
The plugin will show the missing permission like the example above, and you can simply add them _(Permissions Kits Soon<sup>TM</sup>)_. 

The permission list can be found [here](https://github.com/illyria-io/SkyblockX/wiki/Permissions).