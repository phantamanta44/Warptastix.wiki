# Warp commands
Command | Description | Permission(s)
-- | -- | --
`/warp <warp> [player]` | Travels to a warp, or sends another player to a warp if specified. | <ul><li>`warptastix.warp`: use public warps</li><li>`warptastic.warp.other`: warp other players</li><li>`warptastic.warp.bypassprivate`: warp to any private warp</li></ul>
`/warps [-pop] [-s/owner] [page#]` | Displays a paginated list of warps on the server. The `-pop` flag sorts warps by popularity, the `-s` flag restricts shown warps to server warps, and passing a player's name in the owner argument displays only warps created by that player. | <ul><li>`warptastix.list`: list warps</li><li>`warptastix.list.other`: list warps by another player</li></ul>
`/mywarps [page#]` | Displays a paginated list of warps created by the command sender. | <ul><li>`warptastix.list`: list warps</li></ul>
`/warpinfo <warp>` | Displays details about a warp. | <ul><li>`warptastix.info`: display warp info</li></ul>
`/setwarp [-p/-s] <warp> [owner]` | Sets a warp. The `-p` flag makes the warp private, and the `-s` flag makes the warp a server warp. | <ul><li>`warptastix.setwarp.public`: set public warps</li><li>`warptastix.setwarp.private`: set private warps</li><li>`warptastix.setwarp.other`: set warps for other people</li><li>`warptastix.setwarp.server`: set server warps</li></ul>
`/delwarp <warp>` | Deletes a warp. | <ul><li>`warptastix.setwarp.server`: delete server warps</li><li>`warptastix.setwarp.other`: delete other players' warps</li></ul>
`/clearwarps <player>` | Clears a player's warps. | <ul><li>`warptastix.clear`: clear your own warps</li><li>`warptastix.clear.other`: clear other players' warps</li></ul>

# Home commands
Command | Description | Permission(s)
-- | -- | --
`/sethome [owner]` | Sets the home location. Pass a player for the owner argument to set another player's home. | <ul><li>`warptastix.home`: set your own home</li><li>`warptastix.home.intrude`: set other players' homes</li></ul>
`/delhome [owner]` | Clears the home location. Pass a player for the owner argument to clear another player's home. | <ul><li>`warptastix.home`: clear your own home</li><li>`warptastix.home.intrude`: clear other players' homes</li></ul>
`/home [owner] [player]` | Teleport home. Pass a player for the owner argument to go to other players' homes. Pass a player for the player argument to teleport another player. | <ul><li>`warptastix.home`: teleport to your own home</li><li>`warptastix.home.intrude`: teleport to other players' homes</li><li>`warptastix.home.other`: teleport other players</li></ul>

# Other commands
Command | Description | Permission(s)
-- | -- | --
`/warptastix [-r]` | Plugin management command. Pass the `-r` flag to reload the plugin. | <ul><li>`warptastix.reload`: reload the plugin</li></ul>
`/spawn [player]` | Teleports to the world spawn. Pass a player for the owner argument to teleport other players. | <ul><li>`warptastix.spawn`: teleport to spawn</li><li>`warptastix.spawn.other`: teleport other players to spawn</li></ul>