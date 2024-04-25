# Mod Manifest

Mods in Pulsar 4x require a mod manifest file. This file is placed inside the root directory of your mod. The game reads it to gather information on your mod and to know which files to load.

## Properties

| Field | Type | Required | Description |
|-------|------|----------|-------------|
|Author |string|yes|The name of the mod author|
|ModName|string|yes|The name of the mod|
|Version|string|yes|Mod current version|
|Namespace|string|yes|A globally unique namespace that scopes everything your mod adds or changes|
|DataFiles|array|yes|A list of json files your mod should load|