# Changelog

All notable changes to Marlacoo Launcher are documented here.

## v1.0.0

Initial release of Marlacoo Launcher.

### Added
- Full Folia server creation support (alongside existing Paper, Purpur, Spigot, Fabric, Vanilla, Snapshot, Bedrock, PowerNukkitX, Nukkit, Velocity, and Waterfall/BungeeCord support)
- Orphaned server process detection on launch - if the launcher was closed while a server was still running in the background, it now automatically reattaches to it instead of requiring a manual restart
- Confirmation prompt when closing the launcher while a server is still running, explaining that it will keep running in the background
- Two-option delete flow for servers/networks: remove from the list (keeps files on disk) or delete permanently
- Velocity backend servers are now visually grouped underneath their proxy in the sidebar, and un-group automatically if removed from the backend list

### Changed
- Improved sidebar server-type icons for better visibility (previously illegible multi-letter badges)
- Velocity's network management page now matches the styling of the regular server page
- In-app update checks and external IP lookups no longer depend on third-party infrastructure

### Fixed
- Server icon file-lock error that occurred when saving settings while a server was running
- Discord bot connection status not updating correctly without leaving and returning to the Settings page
