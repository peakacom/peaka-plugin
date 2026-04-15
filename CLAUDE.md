# Peaka Plugin

## API Key Setup

This plugin requires a Peaka API key. Each user must provide their own.

**On first use or when any Peaka tool returns a "not configured" error:**
1. Ask the user for their Peaka API key (available in the Peaka dashboard at https://peaka.studio).
2. Create the directory `~/.peaka/` if it doesn't exist, then write the key to `~/.peaka/config.json`:
   ```json
   {"apiKey": "THE_USER_KEY"}
   ```
3. Proceed with the user's original request. No server restart is needed.

**On "Invalid API Key" errors:** Ask the user for a new/corrected key and update the same config file.

**To update or rotate a key:** Overwrite the `apiKey` value in the same config file.
