Sonus allows you to play any sound from vanilla Minecraft or your custom sounds through a server resource pack. This guide will walk you through the entire process of adding a new custom sound to your server and using it with Sonus.

### Index
- [Create Your Resource Pack Folder](https://github.com/bruno-medeiros1/sonus/wiki/Adding-Custom-Sounds/#1-create-your-resource-pack-folder)
- [Create the pack.mcmeta File](https://github.com/bruno-medeiros1/sonus/wiki/Adding-Custom-Sounds/#2-create-the-packmcmeta-file)
- [Add Your Sound Files](https://github.com/bruno-medeiros1/sonus/wiki/Adding-Custom-Sounds/#3-add-your-sound-files)
- [Define Your Sounds in sounds.json](https://github.com/bruno-medeiros1/sonus/wiki/Adding-Custom-Sounds/#4-define-your-sounds-in-soundsjson)
- [Host Your Resource Pack](https://github.com/bruno-medeiros1/sonus/wiki/Adding-Custom-Sounds/#5--host-your-resource-pack)
- [Configure Your Server](https://github.com/bruno-medeiros1/sonus/wiki/Adding-Custom-Sounds/#6-configure-your-server)
- [Configure Sonus](https://github.com/bruno-medeiros1/sonus/wiki/Adding-Custom-Sounds/#7-configure-sonus)


***


### 1. Create Your Resource Pack Folder
First, you will need to create the folder structure for your resource pack on your computer.

- Create a new folder and give it a name, for example, `SonusSounds`.
- Inside `SonusSounds`, create a folder named `assets`.
- Inside `assets`, create a folder named `minecraft`.
- Inside `minecraft`, create a folder named `sounds`.
- Inside `sounds`, create a folder for your custom sounds. A good name is `custom`.

Your final folder structure should look like this:`

```
SonusSounds/
├── pack.mcmeta
└── assets/
    └── minecraft/
        ├── sounds/
        │   └── custom/
        └── sounds.json

```


***


### 2. Create the `pack.mcmeta` File
Every resource pack needs a `pack.mcmeta` file. Create this file inside your main `SonusSounds` folder.

Copy and paste the following content into it. You can change the description. The `pack_format` number depends on the Minecraft version you are targeting. Let's use an example for `1.21`.

```
{
  "pack": {
    "pack_format": 32,
    "description": "Custom sounds for my server"
  }
}
```

> [!NOTE]
> `pack_format: 32` is for Minecraft 1.21.x. You can find a full list of pack formats [here](https://minecraft.fandom.com/wiki/Pack_format) if you need to support other versions.


***


### 3. Add Your Sound Files
Now, place your `custom` sound files into the custom folder you created.

The sound files must be in `.ogg` format. You can use a free online converter if your sounds are in `.mp3` or `.wav`.

Let's say you have a sound file named `marketplace_ambiance.ogg`. You would place it here:
```
SonusSounds/assets/minecraft/sounds/custom/marketplace_ambiance.ogg
```


***


### 4. Define Your Sounds in `sounds.json`
Next, you need to tell Minecraft what your custom sound is called. Create a file named `sounds.json` inside the `minecraft` folder (`SonusSounds/assets/minecraft/sounds.json`).

In this file, you will define your new sound event. The name you choose here is the one you will use in Sonus.

```
{
  "custom.marketplace_ambiance": {
    "sounds": [
      "custom/marketplace_ambiance"
    ]
  },
  "custom.haunted_whispers": {
    "sounds": [
      "custom/whisper1",
      "custom/whisper2",
      "custom/whisper3"
    ]
  }
}
```

- `custom.marketplace_ambiance`: This is the sound ID you will use in Sonus's `sounds.yml`.
- `"custom/marketplace_ambiance"`: This points to the `marketplace_ambiance.ogg` file inside your `sounds/custom` folder.
- You can also have one sound event play a random sound from a list, like in the `custom.haunted_whispers` example.


***


### 5.  Host Your Resource Pack
Zip the contents of your `SonusSounds` folder (the assets folder and the `pack.mcmeta` file).

Upload this zip file to a file hosting service that provides a direct download link. Dropbox is a popular choice (you need to change the `?dl=0` at the end of a share link to `?dl=1`).

Copy the direct download link.


***


### 6. Configure Your Server
In your server's `server.properties` file, find the `resource-pack` line and paste your direct download link.

```
resource-pack=https://www.dropbox.com/s/your-link-here/SonusSounds.zip?dl=1
```

You may also need to get the SHA-1 hash of your zip file and add it to the `resource-pack-sha1` line for security.

> [!NOTE]
> For steps 5 and 6, you could also use a plugin that manages all of this. **ForcePack** is an example of that, and you can know more about it [here](https://modrinth.com/plugin/forcepack)


***


### 7. Configure Sonus
Finally, open your `plugins/Sonus/sounds.yml` file and create a new sound profile using the sound ID you defined in your `sounds.json`.

```
sound-profiles:
  MARKETPLACE_CROWD:
    sound: "custom.marketplace_ambiance" # This matches the key from sounds.json
    source: AMBIENT
    volume: 1.0
    pitch: 1.0
    loop: true
    loop-time: 120
```

After restarting your server, players will be prompted to download the resource pack, and your custom sounds will now work with Sonus!