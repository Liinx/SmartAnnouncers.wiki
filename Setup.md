## Install setup for the plugin

### Install setup for a single Spigot server

1. Buy the plugin.
2. Put the `jar` in the `plugins` folder of your server.
3. Add [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) if you want placeholder support.
4. Add [Vault](https://www.spigotmc.org/resources/vault.34315/) if you want group related features to work.
3. Start the server.
4. Thats it the plugin will load and generate everything else.

_You need to have Java 8 or higher in order for plugin to work properly._  

## Building your first announcer

First lets go over all of the possible fields you can use and what do they do.

| Field name             | Required     | Default      | Description                                                                                    |
| :--------------------: | :----------: | :----------: | -----------------------------------------------------------------------------------------------|
| **message-name**       | yes          | null         | Used to enter message names(keys) that will bring linked message to that key<br> back to the announcer, you can put multiple message names here in the form of a yaml list or just one as a single property.                                     |
| **delay**              | yes          | -1           | Interval in seconds, it tells the announcer to send message every X second you<br> put there       |
| **limit**              | no           | 0(unlimited) | Sets the limit for the announcer meaning that announcer message can be seen <br>by player only X times you put there.                                                                                                                                    |
| **enabled**            | no           | true         | If announcer is tuned on or off.                                                               |
| **prefix**             | no           | false        | If true announcer messages will come with plugin prefix attached,                              |
| **show-on-join**       | no           | false        | If true announcer will send message when players join but will still respect the<br> interval and limits, also synced announcers cant be used as join types.                                                                                          |
| **random**             | no           | false        | If true announcer will pick random message from the offered one in the <br>`message-name` to send.                                                                                                                                                   |
| **synced**             | no           | true         | If true announcer will send messages to everyone who are eligible to see them <br>at the same time, if false each player will receive message when they meet the requirements.                                                                        |
| **multilined**         | no           | false        | If true all messages that are in the `message-name` will be sent at once in the<br> order they wore entered, you can use this to style multilined messages with headers and footers.                                                                   |
| **aligned-center**     | no           | false        | If true messages will be aligned on center instead of the left side.                           |
| **show-groups-only**   | no           | false        | If true announcer will still show messages to players that dont have the rank with<br> the default limit and delay, if false only player with groups entered in `required-groups` will see them.                                                   |
| **required-groups**    | no           | false        | Here you put group that can see the messages and there group limits and delays, <br>it can be used as a single property, list or a parent field.                                                                                                      |
| **required-worlds**    | no           | false        | Here you can enter a single property or a list of the worlds in which the <br>announcer will work, if empty it will work in all worlds.                                                                                                              |   
