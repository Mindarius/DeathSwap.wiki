DeathSwap is a minecraft minigame in which players attempt to outlast the competition through wits and reactions rather than direct PvP. Traditionally a 2 player game, I've made a version of it which can support as many players as your server can handle. During the game, players are periodically teleported to the location of a different player after a brief warning, players will attempt to set up their location to be in a death trap by the time the swap happens: falling off a cliff, in a lake of lava, surrounded by the ruthless undead, etc.

The usage of the plugin is simple.

Simply load up a server, get everyone online who wants to play, and enter "/start". This reset all players' inventories, and do an initial swap to ensure nobody got an unfair advantage of planning time.

Prior to the game starting, players can enter "/rtp" to be teleported to a random location on the map to better ensure players don't directly encounter each other.

There are a number customizable settings in the plugin which can be changed with the "/rule" command.
interval - takes an integer as it's parameter, this is the amount of time in seconds between each swap.
anyoneStart - true/false, if true allows any player to initiate the game, otherwise only server operators will be able to do so.
radius - takes an integer, the maximum distance from the world spawn which players can be placed by /rtp
freeze - true/false, by default true, will freeze (and make immune) all players for 10 seconds during a countdown to game start, ensures fair warning to the start for all players, and allows them to get their bearings before the start.
doubleFirst - true/false, while true will double the amount of time before the first swap so that players have more time to prepare.