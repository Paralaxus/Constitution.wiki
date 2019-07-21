### Command Permissions Nodes

***

## Permission Command Nodes:
**_[All Permission Nodes Come with - (exception) and * (all) support]_**
** Please Read The Permissions System Page For Detailed Information On Assigning Permission Nodes.
***

> Node:
>> Command Syntax:
>>> Brief Description:
***
> **constitution.cmd.perm**
>> /cnp <command>
>>> Root Command For All Permission Commands
***
> **constitution.cmd.perm.config**
>> /cnp config <command>
>>> Base Configuration Parent Command
***
> **constitution.cmd.perm.config.reload**
>> /cnp config reload
>>> Reloads Configuration Files
***
> **constitution.cmd.perm.group**
>> /cnp group <command>
>>> Base Group Command/Parent Command For Group Sub Commands
***
> **constitution.cmd.perm.group.info**
>> /cnp group info <Group>
>>> Shows In-Depth Properties of Sender or Targeted Group
***
> **constitution.cmd.perm.group.list**
>> constitution.cmd.perm.group
>>> /cnp group list
***
> **constitution.cmd.perm.group.add**
>> /cnp group add <name> [parents]
>>> Creates Group With Provided Name and Optional ParentGroup
***
> **constitution.cmd.perm.group.delete**
>> /cnp group delete <name>
>>> Deletes A Selected Group
***
> **constitution.cmd.perm.group.rename**
>> /cnp group rename <group> <name>
>>> Renames A Selected Group
***
> **constitution.cmd.perm.group.desc**
>> /cnp group desc <group> <desc>
>>> Sets/Overwrites the Description of target Group
***
> **constitution.cmd.perm.group.prefix**
>> /cnp group prefix
>>> Base Group Prefix Editing Command
***
> **constitution.cmd.perm.group.prefix.add**
>> /cnp group prefix add <Group> <Prefix>
>>> Creates Prefix For Specified Group
***
> **constitution.cmd.perm.group.prefix.remove**
>> /cnp group prefix remove <Group>
>>> Removes/Clears The Specified Group's Prefix
***
> **constitution.cmd.perm.group.suffix**
>> /cnp group suffix
>>> Base Group Suffix Editing Command
***
> **constitution.cmd.perm.group.suffix.add**
>> /cnp group suffix add <Group> <Suffix>
>>> Creates Suffix For Specified Group
***
> **constitution.cmd.perm.group.suffix.remove**
>> /cnp group suffix remove <Group>
>>> Removes/Clears The Specified Group's Suffix
***
> **constitution.cmd.perm.group.perm**
>> /cnp group perm <command>
>>> Base Group Permission Editing Command
***
> **constitution.cmd.perm.group.perm.add**
>> /cnp group perm add <group> <perm>
>>> Adds Selected Permission Node To A Defined Group
***
> **constitution.cmd.perm.group.perm.remove**
>> /cnp group perm remove <group> <perm>
>>> Removes Selected Permission Node From a Defined Group
***
> **constitution.cmd.perm.group.perm.list**
>> /cnp group perm list <group>
>>> Lists The Permission Nodes of A Selected Group
***
> **constitution.cmd.perm.user**
>> /cnp user <command>
>>> Base User Editing Command
***
> **constitution.cmd.perm.user.info**
>> /cnp user info <User>
>>> Shows In-Depth Properties of Sender or Targeted User
***
> **constitution.cmd.perm.user.list**
>> /cnp user list
>>> toChatMessage
***
> **constitution.cmd.perm.user.group**
>> /cnp user group <command>
>>> Base Group Editing Command
***
> **constitution.cmd.perm.user.group.show**
>> /cnp user group show <player>
>>> Displays The Groups of A Selected User
***
> **constitution.cmd.perm.user.group.set**
>> /cnp user group set <player> <group>
>>> Sets The Selected User To A Defined Group
***
> **constitution.cmd.perm.user.prefix**
>> /cnp user prefix
>>> Base User Prefix Editing Command
***
> **constitution.cmd.perm.user.prefix.add**
>> /cnp user prefix add <User> <Prefix>
>>> Creates Prefix For Specified User
***
> **constitution.cmd.perm.user.prefix.remove**
>> /cnp user prefix remove <User>
>>> Removes/Clears The Specified User's Prefix
***
> **constitution.cmd.perm.user.suffix**
>> /cnp user suffix
>>> Base User Suffix Editing Command
***
> **constitution.cmd.perm.user.suffix.add**
>> /cnp user suffix add <User> <Suffix>
>>> Creates Suffix For Specified User
***
> **constitution.cmd.perm.user.suffix.remove**
>> /cnp user suffix remove <User>
>>> Removes/Clears The Specified User's Suffix
***
> **constitution.cmd.perm.user.perm**
>> /cnp user perm <command>
>>> Base Permission Editing Command
***
> **constitution.cmd.perm.user.perm.add**
>> /cnp user perm add <player> <perm>
>>> Adds Selected Permission Nodes to Users
***
> **constitution.cmd.perm.user.perm.remove**
>> /cnp user perm remove <player> <perm>
>>> Removes Selected Permission Nodes From Users
***
> **constitution.cmd.perm.user.perm.list**
>> /cnp user perm list <player>
>>> Lists Permission Nodes of Selected User
***