TuxBugs currently contains the following commands:  
* `/bug` - Displays default message based on permissions  
* `/bug report <report>` - Reports a bug and saves it to bugs.yml  
* `/bug help` - Displays the help message  
* `/bug list [page] [filters]` - Lists current bugs  
* `/bug resolve <id>` - Marks a bug as resolved  
* `/bug delete <id>` - Deletes a resolved bug  
* `/bug reload` - Reloads the configs  
  
## In-depth explanations
Now I'll go over each command in a bit more detail, explaining exactly what it does and when to use it. 

### /bug
This command is very simple. If a player has the permission **tuxbugs.help**, then it will display the help message for the plugin. If they do not, it will show a message that is configurable in the `messages.yml` file. Default is usage for **/bug report**.  
  
    # When a player doesn't have tuxbugs.help but doesn't specify a subcommand.
    # For example, player does '/bug' but doesn't have tuxbugs.help
    err-no-help: '&cUsage: /bug report <report>'  
  
### /bug report
This command allows a player to submit a bug report. The permission is **tuxbugs.report** which is `true` by default. The syntax is as follows:  
    /bug report <report>  
What this does is it increments the `Bug count` value in the `bugs.yml` file, then adds the reported bug to the file along with the username of the player that reported it, whether or not the bug is resolved and the current server time, the format for which is configurable in the `config.yml` file. By default the file looks like this:  
``````````
# Storage for bug reports. DO NOT TOUCH the Bug count unless advised.
Bug count: 0
Bugs:
  '1':
    Player: JustThatHat
    Resolved: false
    Server Time: 08/04/2017 06:20:20
    Report: This is an example bug. It will be overwritten as soon as a real bug is reported!  
``````````
This will get longer as more bugs are reported.  
  
### /bug help
This simply displays a help message to any player with the **tuxbugs.help** permission. This is not configurable yet, but it may be in future. It looks like this:
``````````
--------------<Bugs>--------------
/bug help: Brings up this help menu.
/bug report: Reports a bug.
/bug list [filters]: Lists reported bugs.
/bug resolve: Marks a bug as resolved
/bug delete: Deletes a bug report.
/bug reload: Reloads the config.
---------------=(*)=---------------
``````````
  
### /bug list
This is one of the most complex commands in the plugin. It sounds simple, right? It displays all the bugs to any player with the **tuxbugs.list** permission. That's true, but usage is as follows:  
``````````
/bug list [page] [filters]
``````````
`[page]` is an obvious one. It determines the page of bugs shown to the player. `[filters]`, on the other hand, is a little more complicated. This feature allows players to only see bugs submitted by a certain player, or at a certain time, or only show bug reports that have/haven't been resolved. The filters are as follows:
* `p:<player>` - Only displays bugs reported by a specific player.
* `r:<true/false>` - Only shows bugs that have/haven't been marked as resolved.
* `t:<server time>` - Shows bugs submitted at a certain time.  
Note: if you wish to use the `t:` parameter, it is recommended to set the `time-format` in `config.yml` to `dd/MM/yyyy` (or `MM/dd/yyyy` for you Americans).  
``````````
# Date and time format for bug reports, e.g. "dd/MM/yyyy HH:mm:ss"
# It's recommended to set this to just the date if you plan on using the t: parameter in /bug list
time-format: 'dd/MM/yyyy HH:mm:ss'
``````````  
  
### /bug resolve
This command will allow any player with the permission **tuxbugs.resolve** to set a bug's `Resolved` boolean to `true` in the `bugs.yml` file. The usage is:  
``````````
/bug resolve <id>
``````````
where `<id>` is the numerical ID of the bug the player wishes to mark as resolved.  
  
### /bug delete
This command operates in almost exactly the same way as the `/bug report` command. If a player has the **tuxbugs.delete** permission, they will be able to delete any command that has been marked as `Resolved: true`. Usage is also very similar:  
``````````
/bug delete <id>
``````````
Not much to it.  
  
### /bug reload
Again, not much to this command. It will allow anyone with the permission **tuxbugs.reload** to reload all configuration files. There is no special syntax.  
  
That's about it for the commands. If you want an example of how I set up my permissions for PermissionsEx, click [[here|Permissions]].