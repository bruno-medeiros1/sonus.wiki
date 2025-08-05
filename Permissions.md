This page provides a detailed reference for all permissions available in Sonus.

### Index
- [Master Permissions](https://github.com/bruno-medeiros1/sonus/wiki/Permissions#master-permissions)
- [Command Permissions](https://github.com/bruno-medeiros1/sonus/wiki/Permissions#command-permissions)
- [Feature Permissions](https://github.com/bruno-medeiros1/sonus/wiki/Permissions#feature-permissions)


***


## Master Permissions
These are wildcard permissions that grant access to broad categories of features.

`sonus.*`

Description: Grants access to all Sonus plugin features and commands.
- Default: OP

`sonus.command.*`

Description: Allows the use of all Sonus commands.
- Default: OP


***


## Command Permissions
These permissions control access to specific commands and subcommands.

`sonus.command.help`

Description: Allows the use of the `/sonus help` command.
- Default: All players

`sonus.command.reload`

Description: Allows reloading the plugin configuration with `/sonus reload`.
- Default: OP

`sonus.command.wand`

Description: Allows getting the region selection wand with `/sonus wand`.
- Default: OP

`sonus.command.define`

Description: Allows defining new sound regions with `/sonus define`.
- Default: OP

`sonus.command.delete`

Description: Allows deleting sound regions with `/sonus delete`.
- Default: OP

`sonus.command.list`

Description: Allows listing all sound regions with `/sonus list`.
- Default: OP

`sonus.command.set`

Description: Allows binding a sound profile to a region with `/sonus set`.
- Default: OP


***


## Feature Permissions
These permissions grant access to specific plugin features.

`sonus.update.notify`

Description: Receives update notifications upon joining the server.
- Default: OP