MunkiReport Backblaze Module
===================

Reports the local Backblaze backup client status from files on the Mac (including its version file under `/Library/Backblaze.bzpkg`). This module does not query Backblaze B2 or any cloud API, so every value describes the client as last seen at check-in.

Installation
---

1. Install the module on the server as `ofirgalcon/backblaze` into `local/modules/backblaze` (or via Composer, copy/link it into `local/modules/backblaze` or add its vendor path to `MODULE_SEARCH_PATHS` — stock MunkiReport 5 does not scan `vendor/ofirgalcon` by default). Add `backblaze` to `MODULES` in `.env` and run `php please migrate`.
2. Rebuild/reinstall the MunkiReport client package so Macs download the preflight script. Server deploy alone does not update existing Macs.
3. Verify after a check-in on a Mac with Backblaze installed.

Reading the data
---

- **Last reported, not live:** if the local version file is missing or unreadable, the collector only touches its output file, leaving previous contents in place, and an empty report does not clear fields already stored on the server. A row (and its "current status") can therefore persist after Backblaze is uninstalled or collection starts failing — treat values as last successfully reported, and check the Backblaze client on the Mac if a value looks stale.
- `encrypted` is the private-encryption-key setting recorded locally (no private key configured reads as unset/false); it is not an independent check of backup encryption.
- `lastbackupcompleted` is Unix time in seconds.
- `bztempfile_size` is a human-readable size of the whole `/Library/Backblaze.bzpkg` directory, not a single temp file.
- Missing source values can be stored as empty or frozen-looking defaults.

Table Schema
----
* bzversion - VARCHAR(255) - Backblaze Version
* bzlogin - VARCHAR(255)
* bzlicense - VARCHAR(255) 
* bzlicense_status - VARCHAR(255)
* safety_frozen - BOOLEAN
* lastbackupcompleted - bigInt - Last backup completed, Unix time in seconds
* remainingnumfilesforbackup - bigInt
* remainingnumbytesforbackup - bigInt 
* totnumfilesforbackup - bigInt 
* totnumbytesforbackup - bigInt 
* encrypted - BOOLEAN - Private encryption key configured locally (see Reading the data)
* online_hostname - VARCHAR(255) - Backup name / online hostname
* bztempfile_size - VARCHAR(255) - Human-readable size of the whole `/Library/Backblaze.bzpkg` directory