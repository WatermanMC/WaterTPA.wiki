# Commands
**(<> is optional, [] is required):**<br>
**It's really simple!**<br>
`/tpa <player>` - Request a teleport to a player<br>
`/tpahere <player>` - Request a player to teleport to you. Opposite of `/tpa`<br>
`/tpaccept [player]` - Accept the TPA or TPAHere request and optionally choose who you want to be teleported. There might be a delay, check your `config.yml` for info.<br>
`/tpadeny [player]` - Deny the TPA or TPAHere request and optionally choose who you want to deny.<br>
`/tpacancel [player]` - For TPA/TPAHere requesters, cancel the TPA/TPAHere request you sent and optionally choose a player you wanna cancel your pending teleport request.<br>
`/tpatoggle` - Simply toggle your TPA/TPAHere request. If off, they cannot send a request to you.<br>
`/watertpa <reload|info>` - For server admins. Reload and see the information of the plugin.<br>

# Permissions

`watertpa.tpa` - Access to basic WaterTPA Commands (`/tpa`, `/tpaccept`, `/tpadeny`, `/tpacancel` only)<br>
`watertpa.tpahere` - Access to `/tpahere` command.<br>
`watertpa.tpatoggle` - Access to `/tpatoggle` command.<br>
`watertpa.cooldown.bypass` - Bypass the requests cooldown.<br>
`watertpa.delay.bypass` - Bypass the teleport delay.<br>
`watertpa.limit.bypass` - Bypass the outgoing requests limit.<br>
`watertpa.limit.<number>` - Set a custom amount of limit through this permission. So you have have custom limit per-player or per-ground, whatever you want.