Backing up can be as easy as typing `backup` in a server's control panel. However if you are looking for more customization you should use a Backup Profile.
## Backup Profiles
A backup profile is used alongside any backup command to specify the characteristics of the backup.
Currently there are 3 options for each backup profile (more will be added in the future):
#### Save directory:
All backup commands using this profile will be stored in this directory.
You can leave this blank to store the backups in the server's jar directory.
#### Exclude and Include arguments
This is a powerful tool to customize what gets copied.
The include arguments list works as a whitelist. meaning when you add arguments to it, Only the files that match your expressions are included.
The exclude arguments list works as a blacklist. meaning everything is included except for the files that match your expressions.
Examples:
- If you want to backup files that end with an extension (yml for example) you include this argument only `*.yml`.
- If you want to backup everything except for the plugins folder you exclude `/plugins`.
- If you want to only include the world.