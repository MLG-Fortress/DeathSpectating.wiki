Since I am essentially "reimplementing" the death and respawning code, there will inevitably be _some_ discrepancies to a normal player death in Minecraft.

# For server owners
The non-vanilla behaviors this plugin causes are documented here, along with a recommendation of how to deal with each: https://github.com/MLG-Fortress/DeathSpectating/issues?q=is%3Aissue+is%3Aopen+label%3A%22Non-vanilla+behavior%22 (Developers are welcome to help resolve/implement these behaviors via PRs or addons!)

# For developers
Here's the obvious:
* `Player#isDead()` will always return false (except in cases where DeathSpectating does not handle the death, obviously).

Include `Player#hasMetadata("DEAD")` when checking if a player is death spectating or not (and supposed to be effectively "dead"). You can also use `DeathSpectating#isSpectating(Player)` if you're hooking into the plugin.