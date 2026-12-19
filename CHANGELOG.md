# Changelog

### Format: YY.FEATURE.PATCH-NOTE.V
- YY = The year the feature was introduced
- FEATURE = The feature number from that year
    - When a new feature is released in a new year, FEATURE starts at 1
- PATCH = Bug fixes since the last feature added (Year doesn't turn over till new feature is added)
- NOTE = Optional development status "dev", "beta", or "error" to indicate an in-progress version
    - "dev" is refering to a version that has not been deployed
    - "beta" is refering to a version that is deployed while undergoing testing
    - "error" is refering to a version that exists due to system errors that require edits, it can be deployed or not
- V = Optional revision number that corresponds with the current development status (NOTE), starting at 1

A feature is when something is added/removed that changes what the user can do.
Any other changes, regardless of size, is considered a patch. (Very few exceptions)

Note: A change from dev or beta to a release is not impacted by an untestable feature like needing to wait for a
specific platform to have new content. In cases like that, the untested feature can be logged and the version released.
Additional Note: Error versions can have beta, dev, and release version
before and afterwards due to the multi-use of the version type.

## v26.13.0-dev.1 - Dec 18
- Added development branch
- Changed .gitignore
  - Excludes everything by default with exceptions listed
  - Additional exclusions listed just in case

## v26.12.0 - Nov 25
- /help and /dm-help has been alphabetized with some commands pinned at the top and been fixed to be able to list multiple pages when needed
- Feature config has a new menu with 3 features per page and 2 control rows, new current status indicators, and proper viewable definitions while configuration is in process
- Menu collectors have changes to have a 10 minute tomeout but the timer resets upon and button/menu interaction
- Tickets have been redesigned for more configuration, easier setup, proper survey options, and proper ability to close/export/delete tickets
- Inactivity uses the new channel picker to allow searching for ALL channels
- Counters have afunctioning back button and delete option
- Navigation now functions properly
- Verification has the ability to create a bot detection channel now, as well as can send out the notice message
- Kick metrics now uses public data when the linked connection fails (if the counter uses linked connections)

## v26.12.0-beta.4 - Nov 25
- Renamed /invite to /update
- Refreshed the update menu UI
- Replaced the older menus for /feature-config and /logging with multi-page Yes/No toggles
  - Fixed logging Prev/Next handling so page navigation doesn't require logging-set permission
- Fixed Counter Feature 
  - Fixed InteractionAlreadyReplied menu errors
  - Added a delete button
- Added a create-panel picker flow for the ticket panel creation UI
- Edited /set-timezone to use a custom modal flow and removed the additional command field
- Added birthday trigger validation and fixed birthday create/edit handling
- Added a default 5-minute timeout behavior for automod features
- Added punishment/scope editing, rule deletion logging, and fixed getRuleScope for automod
- Role Rewards and Reaction Roles now have backend foundations for conditions, groups, nicknames, and content
- Role selection flows and menus edited for Role Rewards and Reaction Roles
- Accidental limitation for channel pickers to only use announcement channels
- Autopublish, Verification, and Navigation use the new channel pickers
- Fixed InteractionAlreadyreplied handling in link menu
Note: YouTube linking is not publically available and needs to return a Discord error termporarily by default unless in the owner server. (waiting for review)

## Correction to v26.12.0-beta.3
- The /ticket update did NOT include ghost panel cleanup handling
- The /ticket update should have said "permission-based feature grouping" rather than "identical-permission overlap handling"

## v26.12.0-beta.3 - Nov 25
- Added accountLinking.js with OAuth account linking flows, provider configuration checks, redirect/state handling, and token exchange support for linked platform accounts.
- Added auditMonitor.js to poll guild audit logs and report relevant audit events through the logging system.
- Added autoMod.js with per-guild auto-mod rules, rule scope/exclusion storage, rule creation/update/delete helpers, and message moderation handling.
- Added navigation.js for guild navigation messages, channel/description configuration, embed/payload building, and navigation message refresh handling.
- Added reactionRoles.js for reaction-role message storage, style/mode/wrap configuration, option management, and reaction-role message lifecycle handling.
- Added roleRewards.js for role reward storage, reward create/update/delete helpers, reward grant/revoke handling, and metric-based reward application.
- Added tickets.js for ticket panel/type storage, panel creation/update/delete handling, ticket channel workflows, and ticket interaction support.
- Added verification.js with verification setup, permission application, verification payload/bot-detection message handling, member verification, and disable flows.
- Added webhooks.js with webhook provider registration, event dedupe IDs, signature verification, and webhook request handling.
- Added apiLimits.js to track YouTube, Twitch, and Kick quota, rate, and authentication limits, pause affected feature calls, and send hit/recovery alerts with cooldowns.
- Added OWNER_ALERTS_CHANNEL support in .env.example, owner bargaz-alerts channel handling, and guild alert-channel subscription support with owner-priority, best-effort broadcast delivery.
- Added guild status broadcast handling for subscribed status channels, including shutdown messages that do not block bot shutdown on slow or failed guild sends.
- Updated bot.js to wire new feature modules, audit/webhook/ticket/reaction-role/verification handling, API limit alert broadcasting, diagnostics client wiring, and ticket modal/component routing.
- Updated commands.js with new/expanded command menus and flows for account linking, auto-mod, navigation, reaction roles, role rewards, tickets, verification, webhooks/feature configuration, and related interaction handling.
- Updated /ticket with panel channel selection, support for multiple ticket panels, ghost-panel cleanup handling, optional per-type ticket forms/questions, modal-based form answering, and conditional ticket routing targets.
- Updated /verification setup labels to plain language and added a second bot-detection screen with Off, Kick, and Ban options.
- Updated /invite with new feature groupings, identical-permission overlap handling, and a Basic features option for the lowest-permission feature set.
- Updated /features-config with Alerts channel configuration, All On/Off controls, grouped configuration-change logging, and removal of DM from guild feature toggles.
- Updated channelManager.js and storage.js with alerts/tickets channel support, guild alert-channel settings, and ticket form/route/answer storage tables.
- Updated counters.js, youtube.js, kick.js, notifications.js, and platformManager.js to use shared API limit guards, cached social metric results, and safer polling/refresh behavior; Kick metric lookups include an app-token slug fallback for live, viewer, and subscriber data when user-token channel endpoints are unavailable.
- Updated featureSettings.js and guildLogger.js with grouped configuration-change logging support and configuration-change logging enabled by default when logs are enabled.
- Updated utils.js with shared channel select row helpers and updated navigation/commands to use native Discord channel picker/select inputs where applicable.
- Updated diagnosticsNotifier.js, owner.js, and upsNotifier.js to support client-aware diagnostics, owner alert channel delivery, and prioritized status/alert broadcast behavior.
- Updated package.json and package-lock.json for beta.2/beta.3 dependency and version metadata changes.


## v26.12.0-beta.2 - Nov 24
- Changes listed under next commit.

## v26.12.0-beta.1 - Nov 22
- Added guildLogger.js with twenty log categories, forced-on rules while logs is enabled, bulk On/Off controls for enabled and all categories, and a logging-config sanitizer.
- Added command log sessions that edit one message as buttons, selects, and modals are used, plus public slash-response logging for other bots.
- Added log-channel send failure handling that creates a replacement logging channel only when one was configured.
- Expanded storage.js with feature config tables for reaction roles, tickets, navigation, auto-mod, account linking, and role rewards, plus new feature toggles and defaults.
- Added feature config get/set/patch helpers in storage.js and updateFeatureConfig() in featureSettings.js.
- Updated permissions.js with command entries for the new features and changed /logging to a single setup permission.
- Added ensureLogChannel() and the tickets channel purpose in channelManager.js, with tickets_channel_id in guild_settings.

## v26.11.0 - Nov 22
- Created /invite command with menu to select what features you wan to use to give the correct permissions needed
- Added counters with a /counter command that can create locked voice channels that count the number of people, bots, accounts, or people part of a role in a server
- Fixed autopublish by using message.crosspost() instead of message.publish()
- Added DM users count to /stats
- Fixed goodbye messages
- Fixed notification group menu navigation and added proper customization
- Hardened /restore-all to only be usable in the owner server by my user ID

## v26.11.0-beta.2 - Nov 22
- Fixed "10008 Unknown Message" error with flows using modals
- Fixed inactivity and timer IDs (typos/missing prefixes)
- Fixed modal/menu wiring for leave/join, inactivity, timers, and entitlement
- Fixed command registration crashes
- Added full DM support
  - Command registration
  - Rewrote /dm as 3 feature toggles for DMs
  - Added DM gatting
  - Added /dm-help in the same format as /help
- Created /set-timezone using built-in Intl IANA names, defaults to UTC
- Added guild_settings.timezone column to relevant databases
- Timers and Birthdays now use guild/user timezone


## v26.11.0-beta.1 - Nov 22
Note: Version jump due to major additions to update 
- Updated .env to have correct and updated variables, including a few new/updated keys
- Removed YouTube API Key from pm2 logs
- Corrected initDB() so dependant modules load after databases are ready
- Corrected SQLite DO syntax in a migration
- Added user_dm_settings table
- Repaired the storage_notices foreign key
- Added a migration from installer_user_id to user_id for entitlements
- Dropped the obsolette birthday_entries table
- Guarded sendStorageNotice(0 with a permission check
- Fixed shutdownStarted handling
- Bounded shutdown notification work to 2s, allowing SQLite to close cleanly
- Owner updates now use getChannel() instead of ensureChannel()
  - They no longer attempt to create channels
- New guilds now start with most features disabled
- Entitlement toggles now allocate capacity to the server automatically by the user who ran the command
- Disabling an entitlement toggle now removes allocation
- /dm now exists and is only available in a DM setting
- Fixed /features-config guild state handling
- Fixed /autopublish mode:all
- Created /leave-join command for the join and leave features
- Added /test for testing notifications, leave, join, inactivity, logging, and timers
- Rewrote a collecion of commands to use modals instead of message menus
To Do:
- Finish moving some commands to use modals
- Autopublish doesn;t trigger
- Fix entitlement action wiring
- Make Notification groups work
- create /set-timezone
- More smaller changes

## v26.10.2-dev.4 - Nov 21
- Restored missing sotrage.js helper for featureSettings.js and notifications.js can load
- Added missing DM tables user_dm_subscriptions, user_dm_configsm and user_dm_settings.timezone
- Added missing feature settings
- Added missing setup/config helpers
- Added missing DM helpers
- /data delete scope:This DM now clears all DM settings, subscriptions, and configs
- Added autopublish.publishAll() so /autopublish all works and gets logged
- Configured new message defaults

## v26.10.2-dev.3 - Nov 21
- Replaced /channels with /features-config with a popout menu for all configuration
- Added feature toggles for most features though new /feature-config
- Added response type configuration using normal messages and ephemerals (secret messages) including:
  - a global default
  - per feature/command overrides
  - and an "all but command responses" bulk edit
- By default, logging and inactivity features uses normal message default
- /notification test was added and does all test abilities excepts grab from an API
- /notification uses a menu with creator management including:
  - new creator management
  - message options with the ability to retain the creator name
  - ability to manage mentions
  - new menu for destination channels config
  - new refresh controls menu
  - new settings to manage duplicate content (like scheduled streams before a stream)
- Added notifications config for defaults, platform, creator, and "groups" with custom messages, mentions, and creator-on-edit behavior
- Added "groups" to notifications feature, allowing multiple channels from different platforms to announce in the same message
- Added the ability for the same creator to be announced in multiple channels
- Reworked permissions in a popout menu with target-first editing, a review page, paged lists, and made @everyone non-removable
- Added installer detection from guildGreate audit logs with owner fallback to ensure users have the ability to confirgurate the bot
- Added a 1-time entitlement auto-allocation on join/setup for the installer to allocate all entitlements to server to make setup easier
- Added Discord channel inactivity monitor with configurable idle time, message, channels, if bot messages are included, and an optional destination channel
- Added one-shot and recurring reminders, plus flexible birthday commands with loads of customization
- Added autopublish feature for discord announcement channels, including the ability to configure specific channels and to include a;; announcement channels
- Made DM features per-user only and excludes permission checks for DMs and DM groups
- Added /data delete scope:This DM
- Fixed feedback feature minor bugs
- Added a private per-user notice when the bot starts collecting any data on a user pointing to /data view

## v26.10.2-dev.2 - Nov 20
All changes under the next changelog, this commit only exists for simplicity during the process.

## v26.10.2-dev.1 - Nov 20
This update msotly exists for a BargazLive update rather than a BargazBot update
- Feedback form now has backend processes to post messages/tags/emojis/ect in the forums feedback channel in discord
- Reply notifications by email will go through Resend
- Internal HTTP server now binds to 127.0.0.1:3500 by default and is used by the feedback API
- updated evn example with feedback forum, data file, base URL, and Resend settings

## v26.10.1 - Nov 13
- Removed index.html, privacy.html, and tos.html
- Changed README so the license now points to the new legal page
- Deleted the restore copies in databases/ and databases/backups/ and the partial backup files fron the 10th

## v26.10.0 - Nov 12
- Fixed Kick notifications (multiple parameters corrected and used the refresh feature to confirm)
- Fixed /pewrmissions remove failing before it could show a preview
- Fixed startup/shutdown process
- Removed a collection of stale code
- Removed @discordjs/rest, cheerio, discord-api-types, and rss-parser dependencies
- Added /logging with view, set, and reset for the seven categories (feature is not fully coded, just started)
- Added member tracking so per-server data can be reported
- Added /data view and delete for members and services
  - Members can view and delete their own records, with a 24-hour suppression window
  - Server delection selects categories, records the result in the logs channels, and can leave the server
  - Deleting a member's data also withdraws their allocations
- Added /data export as JSON or formatted text, privately orinto a text channel
- Added /data restore
  - Owner can roll back thw whole database
  - Server managers can roll back their server
- Added a server-data deletion flag to permission profiles
- Added automatic database cleanup including a full pass at startup and a daily pass for guilds, channels, and suppressions
- Updated /help to auto-populate, including help for specific commands
- Updated /entitlements to allow ALL platforms to be configred at once
- Updated the creator notification limit message to point at /entitlement allocate
- Updated .env.example to actually match my .env

## v26.9.0 - Nov 10
- Confirmed all features working

## v26.9.0-error.2 - Nov 10
- Updated CHANGELOG.md to have new versioning information
- Updated README.md to have licensing inofrmation

## v26.9.0-error.1 - Nov 10
- Moved backup-databases.js, logging.js, and shutdownCoordinator.js implementations to Bargaz and removed local copies
- Added Bargaz as a GitHub nmp dependency and updated shared-module imports
- Moved UPS status reads, network checks, and polling from upsNotifier.js to Bargaz
  - Kept Discord message formatting and delivery in BargazBot
  - Corrected manual shutdown announcements
  - Added shutdown handling for the shared monitor
- Added diagnosticsNotifier.js to delivery system alerts and recovery notices to the owner errors channel
- Added lifecycle.js to track active Discord callbacks and finish their work before closing SQLite
- Updated commands.js to use shared logging, track permission-menu callbacks, and stop collectors during shutdown
- Updated bot.js to handle SIGINT and SIGTERM, drain active work, stop monitors, disconnect Discord, and close SQLite
  - Prevented PM2 from restarting the bot while the host prepares shut down
  - Updated the health response to report shutdown status
  - Removed temporary startup debugging output
- Updated storage.js to create the database directory when needed and permit another close attempt after a failure
- Added ecosystem.config.cjs with a 65-second PM2 shutdown timeout
- Added .env.example and expanded .gitignore
- Reorganized README for the new desired format
Pending testing: Live Pi operation, diagnostic delivery, preserved server settings, and shutdown during active work.

## v26.9.0-beta.1 - Nov 8
- No changes to the bot, but lots of testing
  - /notification refresh works perfectly
  - Kick integration still seems to be having an issue
  - /channels list shows updates and status (currently it shows one with "BargazBot" and the other without)
  - /channels set includes updates and status
  - Admins now succefully have full access by default
  - /permissions add doesn't actually give a popup
  - /permissions add doesnt work at all
  - /permissions list works  but has a weird format
  - Cannot test /permissions edit since /permissions add doesn't work
  - /entitlement view only shows what "you" have contributed to a server
  - Updates still show "unknown role"
- Possible changes while in Beta:
  - Give people with Manage Server access full config access
  - Add more commands to the defaults that everyone can use
  - Update /help
    - Add the ability to do /help _______ for details on one specific command
  - Remove the everyone field from /permissions add and just add it as an option to the target field
  - Allow the ability to turn off a feature using /channels (probably adding /channels remove)
  - Add a new field to /entitlement view so you can choose to see how much entitlement you've contributed vs how much the server has
  - Remove the "unknown role" field from update messages
  - Add a proper welcome message
  - Make #bargaz appear by default and set all channel configs to it upon joining
  - Add the ability to have a user populated in the message when using /notification message
  - Make the target field on /permissions add & edit a required field (already required on remove)

## v26.9.0-dev.3 - Nov 6
- Reworked UPS monitoring and shutdown process
  - Added network connection information to UPS status messages
  - Added Ethernet and Wi-Fi detection, including Wi-Fi signal strength
  - Added internet connectivity monitoring with multiple endpoints
  - Added automatic shutdown after 2 minutes without an internet connection
  - Preserved existing UPS power and battery monitoring
- Reworked graceful shutdown process
  - Added a two-stage shutdown system with timeouts
  - Added shutdown handlers for stopping bot services
  - Added tracking of active platform jobs before shutdown
  - Added SQLite database closure during shutdown
  - Added fallback shutdown handling if graceful shutdown cannot complete
  - Preserved existing UPS shutdown readiness file
- Fixed BargazBot channel configuration
  - Added separate channel settings for BargazBot Updates and Status
  - Added Updates channel field and migration to SQLite
  - Updated /channels set and /channels list
  - Changed BargazBot update broadcasts to use the configured Updates channel
  - Preserved existing channel fallback behavior

## v26.9.0-dev.2 - Nov 5
- /notification refresh rework
  - Command now grabs most recent content, including a stream that started before the channel was added to being tracked with the bot
  - Prioritized livestreams over regular uploads
  - Added a limit of 2 refreshed per platform, per server, every 6 hours
  - Failed refreshed do not count toward the limit
- Kick notifications debugging
  - Updated API requests to retrieve current stream information
  - Fixed notification tracking so failed announcements do not remove existing tracking information
- Edited YouTube's and Twitch's process for refreshing

## v26.9.0-dev.1 - Nov 5
- Added new levels of configuration to what permissions a person can have to configure BargazBot
- Added individual command and subcommand permissions for users and roles
- Added /permissions edit
- Configured /permissions list for a more detailed display of information
- Added interactive permission configuration menus, moving away from full configuration in the command lines itself
- Added automatic entitlement allocation removal when a user loses access to /entitlement allocate
- Reworked /permissions add and permissions remove to support the new menu-based system
- Server administrators now have default full access to configure BargazBot
- Permission grants from multiple users and roles are now combined in one process
- Updated permission management to support @everyone
- Updated permission-change logging to record previous and new access levels
- Prevented users from receiving /entitlement allocation without /entitlement remove
- Prevented conflicting legacy code from rewriting new changes

## v26.8.1 - Nov 3
- Tested if typo is fixed
- Changed versioning info above to explain why this version, despite not being fully tested, is a release
- Cannot test Kick notifications until a tracked channel posts content

## v26.8.1-dev.2 - Nov 3
- Fixed kick notifications
  - Corrected livestream status detection
  - Corrected stream start time and thumbnail retrieval
  - Imporved detection of new streams and stream reconnections
  - Added error reporting for unexpected kick API responses
- Fixed a spelling error in upsNotifier.js

## v26.8.1-dev.1 - Oct 20
- Added new addition to versioning
- Began code cleanup
  - gitignore has been minimized
  - appLogger functions have change in comments and some functions combined
  - existing function to create a new timestamp was moved to utils from appLogger and renamed
- Deleted saved database files
  - Note: I'm not sure if this will delete it off of the Pi, so this is a test since I don't need those old copies anyways

## v26.8.0 - Oct 2
THE BOT IS FUNCTIONAL!!!
- Reworked creator notifications for YouTube, Twitch, and Kick
- Improved internal event tracking for notifications
- Created entitlements.js for the new entitlement system that controls how many notifications a person can have
- Created /entitlement for viewing entitlement, as well as allowing users to contribute to a server
- Added new user recognition with backups so new users in a server with the bot has entitlement
- Reworked configuration permissions to allow permissions to include or exclude the ability to give others permissions
- Expanded /permissions for adding, removing, and viewing permissions
- Reworked channel configuration to have a fallback plan incase a channel does not exist
- Added/adjusted database tables for entitlements, guilds, notifications, and configuration systems
- Reworked owner functionality to work with new channel management system
- Configured and fixed bugs within the storage/database process
- Updated the /help command to include new features
- Removed legacy notifications files
- Next Up:
  - Fix per-server logging
  - Add welcome/googbye feature
  - Add counting feature
  - Allow /notifications delete to be all of one platform
  - Create /update command

## v26.7.0 - Oct 2
THE BOT IS BACK ONLINE!!!
- Overall code reorganization
  - bot.js now only has starting anf connecting different parts of the bot
  - Created commands.js for slash commands
  - Created channelManager.js for managing channels in BargazBot
  - Created permissions.js for managing who can configure BargazBot in an individual server
  - Created owner.js for owner-specific features and controls
  - Created applogger.js for local console/error logging
- Shash command overhaul
  - Added /help
  - Added /channels for viewing and chaning what channels BargazBot uses in a server
  - Added /permissions for allowing specific roles/users to configur BargazBot
  - Combined the old announcement commands under /notification
  - /youtube_rss_mode is now properly restricted to the owner
- Added permissions system
  - Server owners have permissions automatically
  - Other users and roles can be given permissions with /permissions
- Reworked server logging
  - Added guild_log_settings to SQLite
  - Added customization to what each server logs
  - Note: Discord can share server history, but it is NOT saved locally
- Reworked local logging/monitoring
  - Local console and error logs now are stored on the pi and discord
- Renamed and added to .env
- Fixed multiple typos in SQLite schema and in general
- Removed audit.json
- Removed the old notification system from bot.js
- Confirmed bot structure and that it starts
- Confirmed /ping, /help, and /channels are working
- Next Up:
  - Rework notifications feature
  - Allow servers to choose if added roles/users to permissions can give others permissions
  - Test remaining untested features

## v26.6.3 - Oct 1
- Removed old audit.json from June 30th debugging (unneeded)
- Fixed minor bug in config.js preventing ups shutdown

## v26.6.2 - Oct 1
- Replaced and expanded SQLite schema in storage.js for a full database structure
  - Includes structures for upcoming features and new fields for existing ones
- Recreated qutomatic database backups
- Added backup-databases.js specifically for database logs

## v26.6.1 - Sep 29
- Started debugging code
- Started work on new database structure

## v26.6.0 - Sep 29
- Pi was re-imaged and hosting environment was rebuit
  - Including Debian 13/Trixie
  - Node/npm dependencies
  - restoring github repository
  - recreating .env
  - SSH access
  - Tailscale
  - firewall & security setup
  - PM2 qutomatic startup
  - Docker was not reconfigured
- Dockerfile, .dockerignore, and docker-compose.yml were removed
- Tailscale funnel health endpoint was created
- UptimeRobot configured to check health endpoint
- Configured new wifi connection (will be ethernet possibly in the future)
- UPS HAT was physically installed and setup, including monitoring
- Configured automatic graceful-shutdown (shutdownCoordinator.js created) and created a manual command for it 
- Created upsNotifier.js and updated bot.js for direct reports from BargazBot into Discord
- Health monitor now has HEAD and GET support (GET is more detailed though)
- SQLite setup was made with exception of backups

## v26.5.19 - July 15
Note: This was actually done on June 30 but never committed
- Changed to better-sqlite3
- Adjusted a collection of files for better0sqlite3 compatibility
- Did some minor bug fixes when seen

## v26.5.18 - Jun 30
Note: This was committed on June 30, but actually done a few days prior
- Fixed DB_PATH declaration conflict
- Fixed SQLite compatibility issues by switching to better-sqlite3
- Fixed npm vulnerabilities
- Created audit.js
- Created automatic backups for databases (scripts, cron, and all)
  - Hourly keeps the past 6
  - Daily keeps the past 7
  - Weekly keeps the past 5
- Confirmed Docker's restart policy is working

## v26.5.17 - Jun 25
- Created GitHub page for ToS and Privacy Policy
- Created Terms of Service
- Created Privacy Policy
- Verified Discord Bot
- Fixed bot permissions to not use administrator

## v26.5.16 - Jun 10
- Merged accidental changelog.md creation that had only v26.5.15 (also fixed the version number)
- Changed bot runtime from manual on Pi OS to Docker
- Introduced Docker containerization
- Added Dockerfile for build environment
- Implemented Docker compose for simplified use
- Configured volumne mounts for SQLite Database storage and log storage
- Allowed SQLite and Docker to auto-start
- Verified stability of SQLite and Docker
- Fixed a variety of minor bugs throughout the repository
- Completely rewrote config.js
- Largely changes storage.js

Next Up:
- Backup SQLite Databases
- Remove password for bot user on Pi
- Debugging actual code & testing

## v26.5.15 - Jun 9
Migrated bot from Pi3 to Pi4B
- project moved from ~/bot to ~/apps/discord-bot
- reorganized runtime directories
- added package-lock.json
- installed SQLite and Docker (in process of setup)
- fixed firewall
- changed to SSH key login

## v26.5.14 - May 16
Added some code for cmstarscreations.com groups/posts support
- Not public facing yet
- No debugging done
- Only messed with announcements.js and platformManager.js

Note: Bot is still running off of v26.5.10

## v26.5.13 - Apr 25
Started changing bot to use ESM instead of CommonJS
- imports and all calls of functions that I could find
Renamed platformConfig.js to platformManager.js and Created utils.js
- Moved a collection of functions in other files, mainly from announcements.js, to these files
- New organization towards how functionality is organized within bot files
Updated CHANGELOG.md to include feature vs patch definitions

Note: I can garuntee I missed something and don't have time to debug, 
so the actual bot will continue to run on v26.5.10 till I can debug.

## v26.5.12 - Apr 24
Added platformConfig.js (no code yet, but comments of what I will be putting/moving there)

## v26.5.11 - Apr 24
Fixed a collection of comments to say proper information

## v26.5.10 - Apr 19
Replaced more logServerEvent() with logAction() in bot.js for the areas that I missed

## v26.5.9 - Apr 19
Replaced/removed all instances of logWarning and logServerEvent 
(These weren't changed when I merged logging into one function, hense the recent issues)

## v26.5.8 - Apr 19
Added temporary console logs in bot.js for debugging

## v26.5.7 - Apr 19
Added timeout to all axios in announcements.js

## v26.5.6 - Apr 19
- Changed order of when channel verification steps happen
- Removed duplicate editReply step

## v26.5.5 - Apr 19
Moved the verified variable in bot.js for /announcement_add above any area that calls said variable

## v26.5.4 - Apr 19
Readded v26.5.3 log with a note

## v26.5.3 - Apr 19 - Skipped version due to rollback/cherry-pick (error arose after change)
Moved the verification log action till after verification in bot.js

## v26.5.2 - Apr 19
Commented out all Rumble code
Awaiting responce from Rumble support.

## v26.5.1 - Apr 4
Changed logging.js
- Merged logAction, logWarning, and logServerEvent into 1 function
    - All server logs go to server log channel
    - All warning and error logs go to my warning logs channel
    - All logs go to my full logs channel
- Added a lot more console usage
- Updated parameters
- Removed cooldown system for the all logs channel
- Changed code format and comments to be more my style

## v26.5.0 - Mar 28
Added logging system
- logging.js file created
- .env now includes 2 different logging channels within my discord server
    - normal log channel for all logs within all servers (this exists soley to see any recurring issues and monitoring)
    - warning log channel for any warnings or issues that are logged
- Logs when:
    - Bot joins new server
    - Announcements are added
    - Announcements are deleted
    - Announcements are modified
    - Verification attempts fail
    - YouTube API is close to out/is out and moving to RSS only
    - Server setup errors
    - NOTE: This will be expanded, but I wanted to add the feature at all before adjusting it
- Logging channel types:
    - ALL logs (private in my server)
    - Warning logs (private in my server)
    - Admin logs (created in all servers the bot is added to)
- Changed the announcements channel command to edit all auto created channels
    - includes option to move the announcements channel
    - includes option to move the logs channel
    - includes option to move both channels to the same spot

## v26.4.2 - Mar 27
- Edited v26.2.3 to include GitHub Repo being made public
- Edited v26.4.1 to say Mar 27 since it was past midnight when change wa made

## v26.4.1 - Mar 27 - NOTE: Versioning *was not changed* in GitHub until this update
Added CHANGELOG.md
- All logs from this log prior was added
- Created versioning system
- Updated version in package.json for the first time

## v26.4.1 - Mar 25
Fixed minor capitalization issue in bot.js

## v26.4.0 - Mar 25
Added YouTube API Quota Tracker Feature
- announcements.js
    - Added RSS feed backup for when API quota is reached/almost reached
    - Made API be the normal mode for posts, videos, and shorts
    - Unsure if streams and premiers still announce when RSS mdoe is on, but even if it does, API is close to being out so it'll stop shortly after
- bot.js
    - Added command that I can use to turn RSS mode on/off (doesn't override the automatic system)
- youtube-quota.js
    - NEW FILE ^
    - Added counter within bot to track quota
    - Added counter reset at midnight for auto RSS mode or the command 
    - Added warning to announcement channel when RSS mode is turned on automatically due to API quota reaching to close
- 

## v26.3.10 - Mar 25
Continued bug from past versions: ID input works, handle, username, and url doesn't work (only for YouTube)
- Changed YouTube channel search to look for non-ID inputs first

## v26.3.9 - Mar 25
Changed the YouTube channel search to use the API to get the channel ID from the input, then use the ID to get the channel information (announcements.js)

## v26.3.8 - Mar 25
Changed forHandle to forUsername in announcements.js for new change with youTube channel lookups

## v26.3.7 - Mar 25
Bot.js
- Fixed issue with data[guildId] not being initiallized/not existing (interaction failed in Discord when confirming to add new announcement in my server)
- Added postTime field
- Added lastCheckTime field

## v26.3.6 - Mar 25
Added contentType as input for the refresh command
- minor changes in announcements.js and bot.js for this feature

## v26.3.5 - Mar 25
Changed announcements feature to prevent blocking, reenable Rumble announcements, and adjust how Twitch information gets recieved
- Added cheerio for HTML parsing for Rumble in announcements.js
    - Many sections in announcements.js changed for this change
- Changed to trying Twitch API first, then go to RSS feed as a backup in announcements.js
- Removed the "coming soon" message for Rumble in bot.js
- Added cheerio to package.json

## v26.3.4 - Mar 25
Making the bot seem more trustworthy and professional - Prevent RSS blocking from Rumble
- Redefined bot network requests to seem more like a trstworthy discord bot than a sketchy website in announcements.js
- Added sleep function for Rumble notifications in announcements,js
- Added break from the last time Rumble's check failed in bot.js


## v26.3.3 - Mar 25
Added note of use of AI in README.md

## v26.3.2 - Mar 23
Removed /setcontenttypes command from bot.js
- Already exists in the edit command
- Weird to be separated

## v26.3.1 - Mar 23
All changed within bot.js, lots of different changes
- Changed command names to allow less confusion when adding new features (I.e: /add moved to /announcement_add)
- Extracted edit featured from /delete command (New command to edit)
- Added minor feature of an auto created channel in a newly joined server for announcements from me
- Added /setannouncementchannel command
- Added /setwelcomemessage command
    - Only admins in MY server can use this
    - Changes the welcome message the bot gives when joining a server
- Added announcement channel logic based on config.js addition
    - Added new embeds for announcements
- Changed Rumble to show as a "coming soon" feature due to issues with RSS and the known issue of no API

## v26.3.0 - Mar 23
Created config.js
- Feature: Allow me to announce updated and stuff to all channels who use the bot
- Server ID and Announcement Channel ID added within .env

## v26.2.7 - Mar 22
Added header to parser to hopefully bypass Rumble's RSS feed blockers

## v26.2.6 - Mar 22
Due to API quota being very small, the checkChannel() function in announcements.js was changed to mainly use RSS and be sparse with API
- Request for quota expansion was given to Google

## v26.2.5 - Mar 22
Did a test commit from my PC
- Prior commits with multiple files was using my laptop, but I hadn't setup the feature on my PC yet

##  v26.2.4 - Mar 22
Added bot invite link to README.md

## v26.2.3 - Mar 22
- Created README.md with basic info like contact information and discord server link
- Made GitHub Repository Public
- Changed bot token (Unsure of exact timing, but changed this at some point, and I think it was with this update)

## v26.2.2 - Mar 22
Debugging new announcements feature
- announcements.js
    - Added parseChannelInput function for the input of handles, usernames, channel IDs, and URLs
    - Modified multiple sections to adapt to the new function
    - Added a "search all" function to the refresh channel function
- bot.js
    - Adjusted multiple sections based on new announcements.js

## v26.2.1 - Mar 22
Fixed minor syntax issue in storage.js

## v26.2.0 - Mar 22
Added support for Twitch and Rumble notifications
- announcements.js
    - Axios still used
    - Added RSS parser for Rumble
    - Added list for platform color and emoji 
    - Added lists for what content is being looked for on each platform
    - Created logic to store Twitch's access token till it expires
    - Added strike through function for when a live stream ends
    - Added Twitch and Rumble to embed builder, channel verification, check channel, and refresh channel functions
    - Removed old processVideo function due to function limitations
    - Changed logic for deciding between posting a new, editing an existing, or skip posting an announcement to include the new types of content and platforms
- bot.js
    - Added code in areas for Twitch/Rumble compatibility given new announcements.js code
    - changed /____youtube to just be /____ (I.e: /addyoutube became /add)
    - Added /setmessage command
    - Added /setcontenttypes command
    - Added the menu to confirm or cancel adding a channel
- package.json 
    - added dotenv, axios, and rss-parser versions
    - removed express

## v26.1.3 - Mar 22
Renamed youtube.js to announcements.js

## v26.1.2 - Mar 22
Fixed comments, minor syntax errors, and grammar

## v26.1.1 - Mar 22
YouTube announcements feature and code readability (All work in bot.js)
- Added comments to existing code
- Added a command builder function
- Created /ping command 
- Created /addyoutube command
- Created /removeyoutube command
- Created /listyoutube command
- Created /refresh command
- Created /setrefreshpermission command
- Added logic to register slash commands, including console feedback
- Blocked non slash command chat input to the bot
- Added logic for checking and saving YouTube channels

## v26.1.0 - Mar 22
Created youtube.js (all version work within this file)
- Feature: YouTube announcements in Discord when a person creates content on YouTube that's being followed
- Converts JS date into a readable format
- Makes Requests to the YouTube API per channel
- Added embed builder function for the announcements
- Added edit history feature
- Created logic to follow for if no new video is announced, the same video from before is found, or if new information is found for a prior video
- Added 5 minute loop to check back in with all YT channels
- Added logic for the /refresh command

## v26.0.11 - Mar 21
Added data.json to .gitignore file

## v26.0.10 - Mar 21
Created storage.js
- Loads and saved data from/to data.json in project directory

## v26.0.9 - Mar 21
Created .gitignore file and added .env and node_modules/ to it

## v26.0.8 - Mar 21
Removed typo in bot.js

## v26.0.7 - Mar 21
Replaced all GatewayIntentBits with IntentsBitField within bot.js due to discord.js update 

## v26.0.6 - Mar 21
Replit to Pi transition
- Removed express server code from bot.js

## v26.0.5 - Mar 21
Replit use to local device (RaspberryPi) transition started
- created .env on Pi
- added .env requirement in bot.js

## v26.0.4 - Feb 15
Replit connection - package.json
- Added express to dependencies

## v26.0.3 - Feb 15
Replit connection & privacy - bot.js
- Added lightweight express server to keep bot alive while using Replit
- Added environment variable for my bot token within Replit and removed the token

## v26.0.2 - Feb 14
Fixed package.json (forgot commas)

## v26.0.1 - Feb 14
Added package.json file
- Basic file setup

## v26.0.0 - Feb 14
Initial bot.js file
- Basic bot setup
- !ping command for test
- Note: GitHub repository is private at this time
