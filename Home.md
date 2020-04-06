

Welcome to the MobManager wiki!

WHAT IS MobManager?

MobManager is a spigot server plugin for minecraft that allows you to control which mobs spawn and which don't.

***

GETTING STARTED:

place MobManager.jar in the plugins folder on your spigot server.

start the server. this will create the config file.
make sure you are op. in game commands will only work for players with op privileges.
in the server console: "op MistressRana" will make player MistressRana an op.

***

COMMANDS:

the config file can be edited directly through in-game commands in real time.

mmset (mob name) (boolean value)

for example,
"mmset creeper false" will update the config file and all creepers on the server will be immediately deleted and creepers will not spawn.

mob name must be typed exactly as it is in the config file (not case sensitive, no spaces) or checks will fail and the mobs will not be deleted.

***

CONFIG:

you can also edit the config file in your ~/plugins/MobManager folder. when you restart the server all mobs with value "false" will be deleted and will not spawn. do not change the mob names in the config file or the plugin will not work properly.
