This page will include all the permissions for TuxBugs, as well as the recommended setup for PermissionsEx.  
Current permission nodes are:  
* **tuxbugs.report** - Gives access to the `/bug report` command and allows a user to submit a bug (default: true)
* **tuxbugs.help** - Gives access to `/bug help` (default: op)
* **tuxbugs.list** - Gives access to `/bug list` (default: op)
* **tuxbugs.resolve** - Gives access to `/bug resolve` (default: op)
* **tuxbugs.delete** - Gives access to `/bug delete` (default: op)
* **tuxbugs.notify** - Allows a player to be notified when a new bug is submitted (default: op)
* **tuxbugs.reload** - Gives access to `/bug reload` (default: op)
* **tuxbugs.admin** - Gives all TuxBugs permissions (default: op)
* **tuxbugs.\*** - Acts the same as **tuxbugs.admin** (default: op)  
  
## Recommended setup for PermissionsEx
Obviously, you don't have to copy this exactly, this is just what I personally use as I feel that it integrates the plugin smoothly into my server environment. If you wish to see this in action, head over to `mc.minetux.com` \*cough\* shameless plug \*cough\*  
``````````
groups:
  Guest:
    options:
      default: true
    permissions:
    - tuxbugs.report
  Helper:
    inheritance:
    - Guest
    permissions:
    - tuxbugs.resolve
    - tuxbugs.list
    - tuxbugs.help
  Moderator:
    inheritance:
    - Helper
    permissions:
    - tuxbugs.delete
  Administrator:
    inheritance:
    - Moderator
    permissions:
    - tuxbugs.admin
``````````
That's about it for permissions to be honest. If you want more information on the commands, click [[here|Commands]].