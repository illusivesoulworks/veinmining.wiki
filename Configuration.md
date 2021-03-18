Vein Mining is designed to be highly configurable, allowing users and modpack developers to tailor the behavior towards their own preferences and sense of balance within the ecosystem.

## Location
### Forge:
**Server***: `veinmining-server.toml` in `serverconfigs` in the world save

**Client**: `veinmining-client.toml` in `config` in the root

***Note**: Server configuration files can be placed in `defaultconfigs` in the root in order to provide default settings for all newly created worlds.

### Fabric:
**Universal**: `veinmining.json5` in `config` in the root

## Configuring Blocks
The two most important configuration options for configuring blocks are the `blocks` list and the `blocksPermission` setting.

`blocksPermission`

This determines whether the `blocks` list is a whitelist or a blacklist. A whitelist means that _only_ those blocks _can_ be vein mined. A blacklist means that _only_ these blocks _cannot_ be vein mined.

`blocks`

This is a list of blocks that are whitelisted/blacklisted according to the above `blocksPermission` setting. The format is `modid:name`. Tags in the format of `#modid:tag` are also acceptable.

## Popular Settings

### Ores Only
**Forge**:
```
blocks = ["#forge:ores"]
blocksPermission = "WHITELIST"
```

**Fabric**:
```
"blocks": ["#c:ores"]
"blocksPermission": "WHITELIST"
```

### Trees Only
**Forge**:
```
blocks = ["#minecraft:logs"]
blocksPermission = "WHITELIST"
```

**Fabric**:
```
"blocks": ["#minecraft:logs"]
"blocksPermission": "WHITELIST"
```