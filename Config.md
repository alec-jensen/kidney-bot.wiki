The configuration for kidney bot is stored in `config.json` in the root project directory. Manual configuration is not required, you can run the `setup.py` file for easier configuration.

### `token` (required)
Type: `string`

Token is your Discord bot token.

### `dbstring` (required)
Type: `string`

Connection string for MongoDB database.

### `ownerid` (required)
Type: `integer`

The user ID of the bot owner.

### `report_channel` (required)
Type: `integer`

The channel ID for user reports.

### `error_channel` (required)
Type: `integer`

The channel ID for error reporting.

### `perspective_api_key` (optional)
Type: `string`

Your Perspective API key. If not provided, AI message filtering features are disabled.

### `prefix` (optional)
Type: `string`

The prefix to use for prefix commands. (there are no user-facing prefix commands)

### `langfile` (optional)

The path to the language file.

### `heartbeat_url` (optional)

The bot will send POST requests to this URL every 30 seconds. This can be used for heartbeat monitoring services.