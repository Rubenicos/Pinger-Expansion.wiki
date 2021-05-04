This expansion is a recoded version from original one made by clip.

Pinger-Expansion allow you to ping other servers by adding placeholders to [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/).

## Installation
1. Download the last build from [here](https://github.com/Rubenicos/Pinger-Expansion/actions).
2. Unzip the file.
3. Go to your server and drop .jar file on plugins/PlaceholderAPI/expansions.
4. Use `/papi reload`

## Configuration
Pinger config location is at plugins/PlaceholderAPI/expansions/Pinger/settings.yml

Commented default configuration:
````yaml
# Texts will be display for some things
text:
  online: '&aOnline'
  offline: '&cOffline'
# Default values configuration
defaults:
  # Default check interval for IPs (in seconds)
  check-interval: 30
  # Default cache time (in seconds)
  cache-time: 20
# Ip tables configuration
iptable:
  # Table identifier in this case is "atable"
  atable:
    - 127.198.0.1
    - 18.264.98.50:25560
# Wep APIs links
web-api:
  # API identifier in this case is "xdefcon"
  xdefcon: http://mcapi.xdefcon.com/server/{ip}:{port}/full/json
  mcapi: https://mcapi.us/server/status?ip={ip}&port={port}
  mcsrvstat: https://api.mcsrvstat.us/2/{ip}:{port}
  snowdev: https://mcstatus.snowdev.com.br/api/query/v3/{ip}:{port}
  mc-api: https://eu.mc-api.net/v3/server/ping/{ip}:{port}
````