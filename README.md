# Minecraft Server Auto Start/Stop 

This tool listens for Minecraft client connections and starts/stops your server automatically.

## Requirements
- Windows
- Java installed and available in PATH
- Minecraft server files in the configured folder

## Quick Start
1. Place the EXE in the folder the same as your server.jar.
2. Run the EXE once to generate the config file:
   - minecraft_server_auto_start_stop_config.yaml
3. Edit the config file and set:
   - rcon_password (this .exe make use of Minecraft rcon to stop the server)
   - server_jar (your server jar filename)
4. Run the EXE again.

## Config Options (minecraft_server_auto_start_stop_config.yaml)
- host, port: Listener IP/port for Minecraft clients
- rcon_host, rcon_port, rcon_password: RCON settings
- server_dir, server_jar, server_ram: Server launch settings
- shutdown_timer, check_interval: Auto-shutdown timing
- tps_tracking: Enable TPS tracking
- csv_logging: Enable CSV logging
- show_server_cli: Show or hide the Minecraft server CLI window
- use_whitelist/use_blacklist: IP access control

## Files Created
- minecraft_server_auto_start_stop_config.yaml
- historylaunches.csv (created when CSV logging is enabled)

## Troubleshooting
- If RCON fails, verify that enable-rcon=true in server.properties and the password matches your config.
- rcon password is a must in order to use 
