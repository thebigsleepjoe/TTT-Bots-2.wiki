# Using Navmesh Optimizer

## What is Navmesh Optimizer?

Navmesh Optimizer is a tool created by @StrawWagen on GitHub. It is a Garry's Mod tool used to create navmeshes in real time, and optimize them.

It is particularly useful with the TTT Bots, as it allows you to very quickly create a navigational mesh.

## Before Proceeding

Obviously, make sure you have downloaded the tool either from [GitHub](https://github.com/StrawWagen/navmesh_optimizer) or [Steam](https://steamcommunity.com/sharedfiles/filedetails/?id=2878197619).

You also must be a server admin capable of running `sv_cheats 1` in game without issues.

## How to Use

1. Load the map in Garry's Mod.
2. Run `sv_cheats 1` in the console.
3. Next, run `nav_generate_cheap_expanded`. This will generate a reasonable quality navmesh without requiring a map restart.
4. Now, run `ttt_bot_nav_cullconnections`. This removes strange connections that might confuse the bots (such as jumping up an unreasonably tall height).
5. (OPTIONAL, YOU CAN SKIP THIS STEP) *This will require a map reset!* Run `nav_analyze` to ensure hiding/cover spots are up-to-date; this also bakes visibility data into the navmesh, but this isn't important for this addon.
6. Disable sv_cheats by running `sv_cheats 0` in the console.
7. Run `ttt_bot_nav_markdangerousnavs` to automatically mark any dangerous nav areas on the navmesh for the bots.
8. If the bots aren't working, you can run `ttt_bot_reload` to completely reload the script on the server.

You're all done!

## Conclusion

This tool is very useful for quickly creating a navmesh for TTT Bots. It is very easy to use and can be done in a matter of minutes, with minimul server disruption.