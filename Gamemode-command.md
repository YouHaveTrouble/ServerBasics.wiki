Gamemode command has been upgraded and uses `serverbasics.command.gamemode` permission. To set someone elses gamemode you need `serverbasics.command.gamemode.others`. To set any of the gamemodes you need a distinct permission for it.

`serverbasics.command.gamemode.self.survival` for setting survival mode for yourself

`serverbasics.command.gamemode.self.creative` for setting creative mode for yourself

`serverbasics.command.gamemode.self.spectator` for setting spectator mode for yourself

`serverbasics.command.gamemode.self.adventure` for setting adventure mode for yourself

`serverbasics.command.gamemode.others.survival` for setting survival mode for others

`serverbasics.command.gamemode.others.creative` for setting creative mode for others

`serverbasics.command.gamemode.others.spectator` for setting spectator mode for others

`serverbasics.command.gamemode.others.adventure` for setting adventure mode for others

`serverbasics.command.gamemode.self.*` will grant all permissions for changing player's own gamemode

`serverbasics.command.gamemode.others.*` will grant all permissions for changing other players gamemode

Additionally, gamemode command can also change offline players gamemode, the only condition for this to work is targetted player had to log in at least once.