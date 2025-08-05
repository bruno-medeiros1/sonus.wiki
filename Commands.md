## Commands

This page provides a detailed reference for all commands available in Sonus. The base command is `/sonus`.

### Index

* [General Commands](https://www.google.com/search?q=https://github.com/bruno-medeiros1/sonus/wiki/Commands%23general-commands)
* [Region Management Commands](https://www.google.com/search?q=https://github.com/bruno-medeiros1/sonus/wiki/Commands%23region-management-commands)

***

### General Commands

`/so help [page]`

**Description:** Displays a paginated and interactive list of all available plugin commands.
- **Permission:** `sonus.command.help`
- **Default:** All players
- **Argument(s):**
  - `<page>` (Optional): The page number of the help menu you want to view.

Example:
```
/ee help 2
```

`/so reload`

**Description:** Reloads all plugin configurations, including `config.yml`, `sounds.yml`, and `regions.yml`.
- **Permission:** `sonus.command.reload`
- **Default:** OP only

***

### Region Management Commands

`/sonus wand`

**Description:** Gives you the region selection wand, used to select the corners of a sound region.
- **Permission:** `sonus.command.wand`
- **Default:** OP only

***

`/so define <name>`

**Description:** Creates and saves a new sound region using the two corner points you have selected with the wand.
- **Permission:** `sonus.command.define`
- **Default:** OP only
- **Argument(s):**
  - `<name>`: The unique name for the new region.

**Example:**
```
/so define HauntedForest
```

***

`/sonus delete <name>`

**Description:** Permanently deletes an existing sound region.
- **Permission:** `sonus.command.delete`
- **Default:** OP only
- **Argument(s):**
  -  `<name>`: The name of the region to delete.

**Example:**
```
/sonus delete HauntedForest
```

***

`/so list`

**Description:** Displays an interactive list of all currently defined sound regions, including their world, coordinates, and assigned sound profile. Players can click on a region name to teleport to its center.

* **Permission:** `sonus.command.list`

* **Default:** OP only

***

`/sonus set <region> <profile>`

**Description:** Binds a sound profile from your `sounds.yml` to a specific region.
- **Permission:** `sonus.command.set`
- **Default:** OP only
- **Argument(s):**
  - `<region>`: The name of the existing region.
  - `<profile>`: The name of the sound profile to assign.

**Example:**
```
/so set HauntedForest CAVE_AMBIENCE
```