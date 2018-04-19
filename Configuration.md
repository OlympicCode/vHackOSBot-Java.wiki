## Services
vHackOSBot-Java works on services, those are processes responsible for each part of the bot, you can disable a specific server by using these options.

| Node        | Description        | Default value  | Arguments |
| ------------- | ------------- | - | ------------- |
| `update.enabled` | Enables UpdateService, responsible for upgrading and boosting your tasks. | true | |
| `networking.enabled`      | Enables NetworkingService, responsible for attacking and bruteforcing other players.    |   true | |
| `misc.enabled` | Enables MiscService, responsible for the netcoin miner and the ranking history on the `stats` command.     | true | |
| `server.enabled` | Enables ServerService, responsible for opening packages and updating your server nodes | true | |