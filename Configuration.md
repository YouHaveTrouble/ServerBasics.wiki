```yml
# Match message language to player language set in client. If disabled default language is always used
language:

  # Should language of messages be automatically picked from language files when available
  auto-language: true

  # Default language or language to use when auto-language is disabled
  default-language: "en_us"

spawn:

  # Should players always be teleported to spawn after joining the server
  players-always-join-spawn: false

# Custom join and leave messages. You can change them in respective language files
join-leave-messages:

  # Should join messages be entirely disabled
  disable-join: false

  # Should leave messages be entirely disabled
  disable-leave: false

  # Should pugin use custom join messages
  custom-join-message: true

  # Should plugin use custom leave messages
  custom-leave-message: true

chat:

  # Should ServerBasics format chat
  format-enabled: true

  # Format of the chat
  format: "<%nickname%> %message%"

  # Should staffchat be enabled
  staffchat-enabled: true

  # Format of staffchat
  staffchat-format: "<white>[<blue>STAFF<white>] <%nickname%> %message%"

economy:
  currency:
   
    # Symbol displayed after the balance. Can be empty.
    symbol: "$"

    # How many fractional digits to display (has no impact on actual values, it's just for formatting purposes)
    fractional-digits: 2
  baltop:

    # How many entries baltop should have
    size: 10

    # How often in seconds should baltop refresh
    refresh: 30

  # How often player balances should be saved in seconds
  # Do not change unless you REALLY know what you're doing.
  save-interval: 60

# Storage options: sqlite, mysql
# If you're not sure what to do here, leave "type" field at sqlite
storage:
  type: sqlite
  host: localhost
  player_table_prefix: "sbasics_"
  server_table_prefix: "sbasics_"
  database: database
  port: 3306
  username: root
  password: password
  ssl: true
  verifycertificate: true
```