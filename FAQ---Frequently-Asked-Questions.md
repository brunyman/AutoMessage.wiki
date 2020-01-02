### My players can't see the broadcasts!
1. If you are having issues with players not receiving the broadcasts then it is most likely a permission problem.
1. First check the configuration and make sure that the lists are enabled and that there are messages in the lists.
1. Fix any errors then reload the configuration.
1. If your players still cannot see the messages from a list then you must add automessage.receive.(message-list). Where (message-list) would be the name of the list for players to see.
### I can't use apostrophes in my config!
1. To add apostrophes into your config you have to replace all apostrophes that you want to be displayed in the message with ''. This is due to the way that the apostrophes are read by the Bukkit FileConfiguration.
### Need help upgrading to new configuration!
1. Backup your old config.yml by renaming the file
1. Install latest version of AutoMessage on your server
1. Reload or restart your server and let the new config generate
1. Copy each message over from your original config and enclose each message with ' '
1. Reload the config and verify that all messages have copied over correctly
### Configuration being overwritten/erased!
1. Verify that you have the latest version installed
1. Verify if you are running the latest build of spigot
1. Check your config for errors in YAML syntax. Try using an online YAML checker such as one [here](http://ess.khhq.net/yaml/) to debug your config.
1. If any of the above errors did not fix the issue please submit a ticket [here](https://github.com/brunyman/AutoMessage/issues) with a paste of your config, any errors that occur and a description of the problem.