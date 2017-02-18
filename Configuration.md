The configuration is minimal to accommodate for general use cases. More fine-tuned configuration may be better suited for an addon.

```yml
# Respawn time can be a decimal value. Note that your value will be rounded down to the nearest tick (50ms)
respawnTimeInSeconds: 8

# Should players have the deathspectating.spectate permission to be put in death spectating mode?
usePermissionForSpectating: false

# List of DamageCauses that should NOT put a player into spectating mode on death.
# This is useful if you want to prevent players from trying to "abuse" spectating mode
# Also useful for "compatibility" with suicide commands like Essentials; their /kill command circumvents DeathSpectating
useDamageCauseBlacklist: true
damageCauseBlacklist:
- SUFFOCATION
- SUICIDE

# List of worlds where DeathSpectating should be enabled
# Useful if DeathSpectating is somehow incompatible with a minigame plugin, or if you simply don't want to use it on some worlds.
useWorldWhitelist: false
worldWhitelist:
- world
- world_nether
- world_the_end

# List of commands that a player is allowed to use while DeathSpectating.
# Players with deathspectating.commands are not subject to this whitelist.
commandWhitelist:
- me
- m
- msg
- message
- t
- tell
- w
- whisper
- list
- '?'
- info
- report
```