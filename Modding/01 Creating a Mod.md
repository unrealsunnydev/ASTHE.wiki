# How to create a mod

## Mod setup

Creating a mod, you can do almost anything in the game: Changing sprites, music, sounds, texts, code...

The first thing you need to do, is checking if the game supports mods, the faster way is if a folder named `mods` exists in your game path, or if you defined the `MODS_ALLOWED` haxeflag on your built.

If your plan is to use scripts, sorry, but scripts aren't supported by now.

## Creating a `mod.json` file

Mods use a `mod.json` file for metadata, if it doesn't exists, the game will use the folder name as display name;

`mod.json` Structure:

```json
{
    "title": "",
    "description": "",
    "contributors": [
        { "name": "" }
    ],
    "mod_version": "",
    "api_version": ""
}
```

- `title`: Display name of the mod;
- `description`: Describes what your mod do!
- `contributors`: List of who contribute on the mod!
  - `name`: Name of the contributor, or your name
- `mod_version`: Semantic version of your mod (`MAJOR.MINOR.PATCH`);
- `api_version`: Semantic version of the game (`MAJOR.MINOR.PATCH`);

> [!INFO]
> You can learn more when reading the [FunkinCrew's modding guide](https://funkincrew.github.io/funkin-modding-docs/01-fundamentals/01-01-the-metadata-file.html)!