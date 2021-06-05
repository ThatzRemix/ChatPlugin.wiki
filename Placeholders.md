ChatPlugin offers a lot of integrated placeholders which can be used in the plugin's and in other plugins' messages using PlaceholderAPI or MVdWPlaceholderAPI; see the Integrations section to know how to use these two plugins.
There are four types of placeholders which can be specified for basically every message (example `tablists.settings.placeholder-types` in tablist.yml). You can select just the types you need to replace just certain placeholders and then save resources.
Here are the four types:
- `JUST_NAME`: it contains only the {player} placeholder which indicates a player's name.
- `PLAYER`: players-related placeholders (example: {prefix}, {ip_address}, {ping}...)
- `SERVER`: represents server-related placeholders (example: {online}, {date}, {uptime}...)
- `INTEGRATIONS`: other plugins' placeholders hooked *natively*; see Integrations section

Every placeholder specified in the plugin's messages must be closed in `{}`; the ones specified through PlaceholderAPI use `%%` instead (example: %ping%).
## Player placeholders
### Misc
- `player`: display a player's name
- `uuid`: display a player's UUID
- `ip_address`: display a player's IP address
- 