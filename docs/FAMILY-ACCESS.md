# Family accounts, Plex and Navidrome

## First run

1. Open the Beltr dashboard in a browser. New self-hosted installs open
   **Set up Beltr**. On an existing trusted LAN installation choose
   **Settings → General → Accounts → Set up accounts** or open `/setup`. Finish setup on a trusted network
   before sharing the address. On existing installations, **Open dashboard**
   lets you leave without enabling accounts. New self-hosted installs
   require setup before the dashboard is available.
2. Open `beltr-setup-code.txt` in your Beltr data directory with a file
   manager. In Docker this is the folder mapped to `/config`. Paste the
   code into Beltr. If you already configured a shared host password,
   enter that password instead. Someone with only the URL cannot claim
   your server.
3. Choose your admin username and password. Usernames use 1–32 letters
   (a–z), digits, underscores or hyphens and are stored lowercase.
   Use at least 8 characters (maximum 72 UTF-8 bytes). Keep this local admin for recovery.
   Setup closes existing room connections and signs you in.
4. Add optional sign-in and music services or choose **Open dashboard**.
   Return any time through **Users → Sign-in & music**. Saving Plex server access
   checks the server identity immediately.

### Choose a role

| Permission | Admin | Host | Guest |
| --- | --- | --- | --- |
| Join as a phone, queue songs, sing and keep favorites | Yes | Yes | Yes |
| Remove queued songs | Any | Any | Own only |
| Run a TV or console, start rooms and control playback | Yes | Yes | No |
| Use the dashboard, prepare songs and manage music sources | Yes | No | No |
| Change server settings or manage accounts | Yes | No | No |

In **Users**, create a local account, change a role, reset a local password
or remove a user. Changes sign that user out immediately. Role and password
changes preserve the singer ID. Only another admin can remove or demote you.
Beltr keeps at least one local admin. Accounts share a library, room history
and party media. Joining twice with the same account in one room replaces
the first phone connection. Sessions survive restarts until expiry or sign-out. Run one server process per account file.

## Sign in with Plex or Authentik

Set **Beltr web address** to the public HTTPS origin, for example
`https://karaoke.example.com`. The reverse proxy must forward the original
Host, HTTPS scheme and WebSocket upgrade. Trust forwarded headers only from
the actual proxy IP (Uvicorn `FORWARDED_ALLOW_IPS`). Use a trusted certificate
and block direct public access to the backend ports. This screen sets the
address Beltr advertises. It does not create DNS records or certificates.

- **Plex**. Choose **Plex sign-in → Enable Plex sign-in**. Sign-in uses
  the [Plex hosted flow](https://developer.plex.tv/pms/). No library token
  is needed to sign in. Choose manual approval or server access below.
- **Authentik**. Create an OAuth2/OpenID provider and application in
  Authentik. Use a confidential client with an RSA signing key, application
  issuer mode, the openid, profile and email scopes, and the exact redirect
  URL shown in Beltr, e.g. `https://karaoke.example.com/auth/callback`.
  Assign the permitted users or group in Authentik. Enter the issuer
  (`https://auth.example.com/application/o/beltr/`), client ID and secret in
  Beltr. See [Authentik OAuth2 provider](https://docs.goauthentik.io/add-secure-apps/providers/oauth2/).

### Use Plex server access

1. Sign in with your local admin password at the public HTTPS address.
   Under **Users → Sign-in & music → Plex sign-in**, choose **People with
   access to my Plex server**. Enter the server origin as reachable from
   Beltr. Prefer HTTPS. Use HTTP only on a trusted network because Beltr
   relies on the identity returned during setup.
2. Set the default role to **Guest** or **Host**. Enable **Allow new Plex
   sign-ins** for automatic registration. Turning it off keeps previously
   registered users eligible while blocking new accounts.
3. Save to pin the server identity. Confirm the address before saving.
   If you replace the server, save the new server settings again.
4. To use your existing profile, choose **Link my admin account to Plex**
   before your first regular Plex login. Authenticate as the server owner.
   Your password remains available for recovery. To disconnect, sign in
   with that password and choose **Unlink Plex from my account**.

Beltr checks Plex server access on every Plex sign-in. The owner gets
admin access. Without an explicit link, the owner gets a separate profile
when registration is open. Shared users keep their assigned Guest or Host
role. Users without access cannot sign in or file approval requests.
The check applies to the whole server, regardless of which library is shared.

Removing a share does not continuously revoke sessions. To cut access
immediately, remove the Plex share and the corresponding Beltr user.
If the share remains, open registration allows the user to return.
Changing the Plex sign-in settings ends Plex sessions. Switching to manual
approval blocks accounts created through server access until you enable
server access again or remove them and approve a fresh request.

### Manual approval for Plex or Authentik

On first sign-in, ask the administrator to open **Dashboard → Users**.
Verify the provider identity and ID with the person before approving.
Choose a unique Beltr username and role. The user signs in again with their
provider. No local password is created. Matching a local username or email
never links accounts. Requests expire after 24 hours or a server restart.
Remove a linked user in Beltr to end their sessions immediately. A later
request needs approval again. Disabling access at a provider alone does
not close already issued Beltr sessions.

### Phones, TVs and consoles

Connect the app to Beltr. Scan a room QR code or enter the server address
and room code if the room list is unavailable before sign-in. Either use a
local account or select the provider sign-in button. Open the displayed
`/activate` address on a phone or computer, choose a provider and sign in.
If a browser is already signed in, check the account shown before approving.
Enter the code shown on your own device and confirm. The code expires after
five minutes. Start again after first-time admin approval if needed.

Android and iPhone remotes accept all three roles. The Android TV app,
Apple TV and iPhone/iPad console require a host or admin. The Mac wrapper
uses the web sign-in screen. Leave a room or disconnect the console to
sign out. Native clients must be able to reach the Beltr endpoints directly.
An additional interactive forward-auth challenge in front of the API will
prevent native sign-in. Use the built-in provider integration for native apps.

## Upgrades and recovery

Existing installations keep their LAN or shared-password behavior until
account setup. Setting `AUTH_PASSWORD` alone leaves party access open.
Accounts and remote guest invites are separate deployment modes. Leave
`BELTR_REMOTE_GUESTS` and `BELTR_REMOTE_GUARD` off when using accounts.
Existing two-role account files migrate all previous hosts to admin, retaining
their former access and singer IDs. Review the resulting admins and change
room-only operators to hosts. Back up the containing directory before upgrading.

The default account file is `beltr-users.json` under the data directory.
`BELTR_ACCOUNTS_FILE` selects an existing custom file. Mount its containing
directory writable by the server. Keep it outside served and watched folders.
Store the account file, adjacent `.settings` file and backups privately.
The settings file contains provider secrets in plaintext with owner-only
file permissions. The server never sends saved keys back to the settings form.
Enter the key again when editing a connection. Removing a graphical music
configuration restores any corresponding environment override.

For offline recovery only, stop Beltr and run
`python -m backend.services.accounts /path/to/beltr-users.json admin owner`
with the backend dependencies installed. Restart Beltr afterward. The
shared password cannot reset an existing admin. A missing explicitly
configured file or malformed account data stops startup.

## Music connections

### Plex

Open **Users → Sign-in & music → Plex Music → Link Plex account** as
an administrator. Approve access in the Plex tab and return to Beltr within
five minutes. Choose the server, select **Find music libraries**, then pick
the library by name. **Test connection** shows its name, track count and
connection type. **Save and start import** opens the dashboard. This grants
music access independently of Plex sign-in for Beltr users.

Beltr tries local HTTPS addresses advertised by Plex first. If a local
connection fails it can retry through the server’s public HTTPS address.
Automatic discovery uses verified TLS connections to Plex Direct. For a custom
proxy or a LAN address such as a Docker service name, open **Plex Music
(manual setup)**. Enter the server origin and a token with read and download
access. Choose **Find music libraries** or enter a section number, test and
save. The address must be reachable from the Beltr container. Plain HTTP
exposes the token on the network.

The following environment variables are an optional deployment alternative.

| Variable | Value |
| --- | --- |
| `BELTR_PLEX_URL` | Server origin such as `https://plex.example.com:32400` with a trusted certificate and no path or query. Plain HTTP exposes the token on the network. |
| `BELTR_PLEX_SECTION` | Numeric music section key, for example `7` from [the Plex library sections API](https://developer.plex.tv/pms/). |
| `BELTR_PLEX_TOKEN` | Server-side token for an account with read and download access to that music. Limit its access and keep it out of URLs and logs. |

For manual or environment setup, open **Dashboard → Add music → Plex Music
→ Connect**. The server lists supported single-file tracks and their artist, album, title, disc and track
numbers. Rescan in **Settings → Music folders** after changes. Preparing a
track downloads its original audio into Beltr (500 MiB maximum) and runs
the usual duplicate check, lyrics lookup and audio processing. File tags take
precedence over Plex metadata. Playlists, lyrics and audio analysis from
Plex are not imported. Removing the source leaves prepared songs in Beltr.

The dashboard shows progress while you navigate or after you reopen it.
**Settings → Music folders → Import status** reopens the latest scan.
Beltr reads up to 200 tracks per request and retries temporary failures up
to three times. A cancelled or failed scan can resume at its last saved page.
A server restart resumes interrupted work automatically. If the library size
changes or Plex returns duplicate tracks, use **Scan from start**.
The previous catalog stays available until the new scan finishes.

Open **Skipped tracks** to search by artist, title, Plex ID or format and
download a CSV. Save it before starting another scan, which replaces the report.
Beltr accepts single-file MP3, M4A, WAV, FLAC, OGG, AIF, AIFF and WMA tracks.
After correcting a file in Plex, rescan from the start. The import reads track
details only. Audio is downloaded when you prepare a song.

The stored token stays on the server. The browser and catalog receive
a library identifier, never the token. Rotate it in the connection form. An unavailable server leaves the last catalog
intact. If a download fails, check the account's download permission, rescan
and retry.


### Navidrome

Use [Navidrome 0.65 or later with player keys](https://navidrome.org/blog/2026/11/29/navidrome-v0-65-0/).
Create a dedicated key for a user who can download originals. Limit that
user to the music libraries you want available to Beltr. Open
**Users → Sign-in & music → Navidrome** and save the server URL and
player key. The following environment variables are optional alternatives.

| Variable | Value |
| --- | --- |
| `BELTR_NAVIDROME_URL` | Server origin such as `https://music.example.com`, with no path, query or credentials |
| `BELTR_NAVIDROME_API_KEY` | Revocable Navidrome player key, kept on the server |

Open **Dashboard → Add music → Navidrome → Connect**. Beltr lists tracks
through [OpenSubsonic search3](https://opensubsonic.github.io/docs/endpoints/search3/)
and sends the key in form POST bodies. It downloads original audio only
when the host prepares a track. The same size limit, file tag precedence
and karaoke processing apply as for Plex. Neither connector imports
provider playlists, lyrics or analysis. Rescan under **Settings → Music
folders** after changes. A failed scan preserves the previous catalog.

## Beta 3 native connections (#2097)

Before opening the library or socket, check account status. A missing account
endpoint can indicate an older server. Confirm discovery does not advertise
accounts first. A failed probe must offer retry or a return to server selection.
Only Hosts and admins may run a TV. An expired account must stop socket retries.
Forgetting a TV clears both addresses and the server ID and suspends automatic
discovery selection until a deliberate connection succeeds.

Docker bridge networking may prevent LAN multicast discovery. Enter the full
HTTPS address manually or use host networking as described in [Unraid](UNRAID.md).
A manually advertised LAN address cannot make multicast cross a bridge and can
misdirect other clients, so keep manual entry as the fallback.

For an internal Android 2.5.0-beta.3 build, run the following in Beltr/ with
JDK 21 and the Android SDK installed. Install the matching debug APK from
each module's build/outputs/apk/debug on a test device.

```sh
./gradlew -PBELTR_VERSION_NAME=2.5.0-beta.3 -PBELTR_VERSION_CODE=2005000 \
  :androidTvNativeApp:assembleDebug :androidApp:assembleDebug
```

In Xcode use the BeltrTV scheme in appleTvApp/Beltr.xcodeproj and the
BeltrRemote scheme in iosApp/BeltrRemote.xcodeproj. Record the commit with
the tester build. The local Debug version can differ from the store version.

## Beta 3 device approval (#2098)

Keep the bare activation URL and manual code. Add a complete HTTPS link
containing only the ten hexadecimal display characters. The device validates
the origin against the sign-in address in account status. A scan prefills the
code and checks the device type. Approval still needs a separate button press.
Declining invalidates the code immediately. Cancel on the device stops polling.
The secret stays on the polling device. Tickets expire after five minutes and
can only be consumed once. A Guest cannot authorize a TV.

## Remembered devices (#2099)

After upgrading from the memory-only server, sign in once. Browser sessions
last up to 30 days, phone sessions 90 days and TV sessions 180 days. Idle
limits match these hard limits. Activity updates the last-use time at most
every five minutes and never extends the deadline. Sign in again to renew.
In Users, select Signed-in devices to review or revoke individual sessions.
Revocation removes the verifier and closes active sockets for that device.

The private file next to the user file with suffix .sessions contains token
digests and device metadata. Never restore an old copy of it. If damaged,
stop the server, remove only that file and restart to require fresh sign-in.
No existing password or library migration is needed. Pairing codes remain
temporary and anonymous room passes never become account sessions.

## Room-only guests on an account server (#2100)

Leave the legacy remote guard off when using accounts. In **Users**, set a
room guest limit from 1 to 20. Zero disables invitations and is the default.
Save a public HTTPS address first. Reconnect the TV after changing the limit
to display a new QR. Scan to join with a display name or sign in to use an
account. A room code alone cannot grant access.

Each TV invitation lasts four hours and belongs to one live room instance.
Scanning again with the same pass reuses its seat. Changing the limit or
revoking access ends existing passes. Ending, replacing or moving a room
invalidates its passes. Restarting clears all invitations. Anonymous visitors
can use room requests under the existing Guest policy. They cannot use Sing
here, personal accounts, private history, or host commands.

Exclude query strings on /guest from proxy access logs. The application
uses the existing beltr.app/join fragment and native /guest exchange. Never
publish screenshots containing a live invitation.

### Optional Plex refresh notifications

After the first successful Plex music import, [Plex Pass webhooks](https://support.plex.tv/articles/115002267687-webhooks/) can trigger a refresh on Beltr’s next one-minute check. Scheduled refresh still handles missed events and periodic full reconciliation. This feature is off by default.

1. Set `BELTR_PLEX_WEBHOOK_KEY` in the container environment to a dedicated random secret of at least 32 characters. Keep it separate from the Plex token. Recreate the container.
2. On a private reverse proxy, accept POST only from your Plex server, cap requests at 2 MiB and forward to `/api/hooks/plex` on Beltr. Overwrite `X-Beltr-Plex-Key` with the same secret. Use HTTPS or an isolated network. Keep the key out of URLs and logs. Never inject the header on a public route.
3. Add that private proxy URL in Plex Web under Account → Webhooks. Enable library notifications on the server. Add a track in the connected music section and check the import report after the next minute.

A 202 indicates a matching event was queued. A 204 ignores other events and sections. A 404 means the receiver is disabled or the header did not match. Bursts share one refresh. A busy scan defers it. Cancelled or failed imports still follow the normal recovery rules. Removing the key and restarting disables the receiver.
