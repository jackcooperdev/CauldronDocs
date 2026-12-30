---
title: Modpacks
description: 'Modpacks Page'
---

These commands create and manage modpacks. Modpacks are stored in the `modpacks` folder inside the Cauldron folder
and launched with [`start`](/cli/commands/launcher#start). Packs use the
[Cauldron Mod Manager](/modmanager/introduction#pack-format) format.

## createMPack

Create a new modpack and install its mods. If a modpack with that name already exists, the command reports
`Modpack Already Exists with that name`.

Usage:

```bash
cauldroncli createMPack [options]
```

Options:

+ `-v <version>` `--mc_version <version>`: Minecraft Version (Required)
+ `-n <name>` `--name <name>`: Modpack Name (Required)
+ `-l <loader>` `--mc_loader <loader>`: Loader (Default: `vanilla`)
+ `-x <version>` `--mc_loader_version <version>`: Loader Version
+ `--curseforge_mods <mods>`: CSV of CurseForge entries (see [Mod entries](#mod-entries))
+ `--modrinth_mods <mods>`: CSV of Modrinth entries (see [Mod entries](#mod-entries))
+ `-g` `--headless`: Skip interactive elements
+ `-d` `--debug`: Output extra debugging information

Example:

```bash
cauldroncli createMPack -n my-pack -v 1.21.1 -l fabric --modrinth_mods fabric-api,sodium
```

### Mod entries

Each entry is `[type:]slug[@version]`.

+ `slug`: The project slug
+ `version`: (Optional) A CurseForge file ID or Modrinth version ID to pin. This is not the version number. Defaults to
  `latest`. If a Modrinth version ID doesn't match the pack's Minecraft version and loader, the latest version is used
+ `type`: (Optional, CurseForge only) One of `mod` (default), `plugin`, `resourcepack`, `world`, `customization`,
  `datapack`, `addon`, `modpack` or `shader`

```bash
cauldroncli createMPack -n my-pack -v 1.21.1 -l fabric --curseforge_mods jei,resourcepack:<slug>@<fileId>
```

## importMPack

Import an existing CurseForge or Modrinth modpack.

Usage:

```bash
cauldroncli importMPack --premade <base64> [options]
```

Options:

+ `--premade <base64>`: The pack download, encoded as shown below (Required)
+ `-n <name>` `--name <name>`: Modpack Name
+ `-g` `--headless`: Skip interactive elements
+ `-d` `--debug`: Output extra debugging information

`--premade` is the pack's download URL and SHA1 checksum, joined with `;` and Base64 encoded.

```bash
cauldroncli importMPack -n my-pack --premade $(printf '%s' 'https://example.com/pack.zip;<sha1>' | base64)
```

The pack is downloaded, verified against the checksum, and its mods installed. In headless mode, the result contains
the name of the imported pack.

## getMPack

List the mods in a modpack.

Usage:

```bash
cauldroncli getMPack -n <name> [options]
```

Options:

+ `-n <name>` `--name <name>`: Modpack Name (Required)
+ `-g` `--headless`: Skip interactive elements
+ `-d` `--debug`: Output extra debugging information

The mod list is returned as `{ "mods": [...] }`. If the modpack doesn't exist, the command reports
`No Modpack with name: <name>`.

## modifyMPack

Add or remove mods from a modpack.

Usage:

```bash
cauldroncli modifyMPack -n <name> [options]
```

Options:

+ `-n <name>` `--name <name>`: Modpack Name (Required)
+ `--remove <mods>`: CSV of mod slugs to remove
+ `--curseforge_mods <mods>`: CSV of CurseForge mod slugs to add. `[type:]slug[@version]` entries are not supported here
+ `--modrinth_mods <mods>`: CSV of Modrinth mod slugs to add
+ `-g` `--headless`: Skip interactive elements
+ `-d` `--debug`: Output extra debugging information

Mods are removed before new mods are added.

Example:

```bash
cauldroncli modifyMPack -n my-pack --remove sodium --modrinth_mods iris
```
