# Monitors
The 'Monitors' functionality allows the user to monitor specific events, such as when the bot joins a new server, or if the bot encounters an error. Essentially, this is a Discord bot console log, as opposed to only being able to view this specific information via the console window. This can be quiet useful for monitoring various information regarding members, servers, or the bot itself.

## Disclaimers -
- Multiple monitor channels can be set per server, however, `Global` monitors can only be added to one monitor channel on one server.
- You are able to monitor new members that join a server, although, this should not be used as the welcome message for your server. Use the Admin extension's welcome/farewell features instead.
- All subcommands require a special permission. If you are adding monitors, then the required permission will differentiate based on the given monitor. All monitors are accessible by administrators, and server owners, except for monitors listed as `Global`. For more information, refer to the `Monitors` section below.

## Monitors -
Monitors can be added using the `add` subcommand (For more information, refer to the `Subcommands` section.)

Example: `monitors add server_join`

(`Global` means whether the monitor applies to all servers, or only the one specific server.)

| Monitor        | Description                                                                       | Permission      | Global |
|----------------|-----------------------------------------------------------------------------------|-----------------|-----|
| message_delete | Alerts you when a message has been deleted (also includes the message's content.) | Manage Messages+ | No |
| message_edit   | Alerts you when a message has been modified (also includes message's old and new content.) | Manage Messages+ | No |
| channel_add    | Alerts you when a new channel has been created.                                   | Manage Channels+ | No |
| channel_create | Alias of `channel_add`.                                                           | Manage Channels+ | No |
| channel_delete | Alerts you when a channel has been deleted.                                       | Manage Channels+ | No |
| channel_remove | Alias of `channel_delete`.                                                        | Manage Channels+ | No |
| channel_edit   | Alerts you when a channel has been modified.                                      | Manage Channels+ | No |
| channel_update | Alias of `channel_edit`.                                                          | Manage Channels+ | No |
| member_join    | Alerts you when a new member has joined.                                          | Manage Roles+    | No |
| member_leave   | Alerts you when a member has left.                                                | Manage Roles+    | No |
| member_game    | Alerts you when a member has changed his/her currently playing game.              | Manage Server+   | No |
| member_avatar  | Alerts you when a member has changed his/her avatar image.                        | Manage Server+   | No |
| member_username| Alerts you when a member has changed his/her username.                            | Manage Server+   | No |
| member_nickname| Alerts you when a member has changed his/her nickname.                            | Manage Server+   | No |
| member_ban     | Alerts you when a member has been banned.                                         | Manage Server+   | No |
| member_unban   | Alerts you when a member has been unbanned.                                       | Manage Server+   | No |
| command        | Alerts you when a command has been executed.                                      | Only bot owners | Yes |
| errors         | Alerts you when the bot experiences an error.                                     | Only bot owners | Yes |
| command_errors | Alerts you when a command returns an exception (overridden by `errors`.)          | Only bot owners | Yes |
| server_join    | Alerts you when the bot joins a server.                                           | Only bot owners | Yes |
| server_leave   | Alerts you when the bot leaves a server.                                          | Only bot owners | Yes |
| server_remove  | Alias of `server_leave`.                                                          | Only bot owners | Yes |
| server_edit    | Alerts you when a server has updated their information.                           | Only bot owners | Yes |
| server_update  | Alias of `server_edit`.                                                           | Only bot owners | Yes |

## Subcommands -
(Subcommands that are _-_ signifies an empty subcommand.)

| Subcommand    | Description                            | Usage                     | Example                     |Aliases|
| ------------- |:--------------------------------------:|:-------------------------:|:---------------------------:|:---:|
| -             | Lists the monitors that have been set. | monitors                  | monitors                    | list|
| add           | Adds a monitor.                        | monitors add <monitor>    | monitors add errors         | None|
| remove        | Removes a monitor.                     | monitors remove <monitor> | monitors remove server_join | None|
| list          | Lists the monitors that have been set. | monitors list             | monitors list               | -   |
| set           | Sets the monitor channel to the current channel.| monitors set | monitors set | set_channel, channel |
| set_global    | Sets the global monitor channel.       | monitors set_global       | monitors set_global         | set_global_channel, global_channel |