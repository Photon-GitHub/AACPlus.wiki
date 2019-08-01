# Optimized Config Setup Guide
### 1. Stop server

### 2. Install the following jars:

 - [AAC](https://www.spigotmc.org/resources/aac-advanced-anti-cheat-hack-kill-aura-blocker.6442/) (Latest)

 - AACPlus (download from Optimized Discord #aac-plus)

 - [Conditional Commands](https://www.spigotmc.org/resources/conditionalcommands.14295/) (latest)

 - [AACaddtitionPro](https://www.spigotmc.org/resources/aacadditionpro.33590/) (recommended)(optional)

### 3. Start Server (generate files)

### 4. Configure AACPlus config.yml to your desired values
 - See config [here](https://github.com/Photon-GitHub/AACPlus/wiki/AACPlus-Config)

### 5. Get text copy of the desired config (i.e. Optimized, Ghost, etc.) to paste over your AAC config.yml (save file)
 - Repeat step for AACadditionPro if used

### 6. The default setups in the channel account for 1.8 server movements. If you have other versions/clients (i.e. 1.14), make sure you account for those versions in the `Move` check under the `simulate_versions` value. Also remove 1.8 if you do not have 1.8 clients.

### 7. Restart Server
 - DO NOT use any live /reload command or plugin (like Plugman) to reload AAC or any AAC-related content. IT WILL BREAK!