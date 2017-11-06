The files that are generated when the plugin is initially ran are the **config.yml** and the **messages.yml**.

If you do not have those file present in your /plugins/HomesX/ folder after installation, delete the /HomesX/ folder and restart your server.

There should also be a folder inside the /HomesX/ folder named PlayerData. This folder is used to stored individual files for each player that logs onto the server. 

The files are used to store the players information such as: their uuid, last known name, their home set locations, and their cool down times. These files **should not** be manually edited for any reason, as they are created from code in the plugin, and can only be read in the order that it is written.

Instructions inside the files should fairly self-explanatory.

Below are the current files:

[Config.yml](https://github.com/RunsWithShovels/HomesX/blob/master/config.yml)

[Messages.yml](https://github.com/RunsWithShovels/HomesX/blob/master/messages.yml)
