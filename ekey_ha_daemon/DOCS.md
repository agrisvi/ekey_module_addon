# ekey module Daemon

The RS485 backend for the **ekey module fingerprint scanner** (OEM version). It owns the
users, their fingerprints, the automations and the access log, and serves them over an
HTTP/SSE API plus its own management pages.

## First run

1. **Configuration** tab → `serial_port` → pick your RS485 converter → **Save**.
   Required. The add-on exits with *"No serial device selected"* without it, on purpose:
   the fix belongs in this tab, not in a page the add-on serves.
2. **Start**, then open the **Log** tab. Two lines matter:
   - `API token handed to Home Assistant (add-on discovery)` — the ekey integration
     receives the token by itself; see [below](#the-home-assistant-integration). The
     log shows only the token's last four characters (`API token ends in ...1a2b`),
     enough to tell which token a client holds. To see the whole value, see
     [Where to find the API token](#where-to-find-the-api-token).
   - `app_pages: serving 3 page(s)` — confirms the add-on's pages will work.
3. **Sign in to Home Assistant with an administrator account.** The add-on's pages can change
   users, automations and the API token, so its sidebar entry (**ekey admin**) is shown to
   administrators only, and the pages are reachable only through Home Assistant's own login,
   never by address alone. Then open the pages: in the **ekey** sidebar panel (from the integration), choose this
   add-on's scanner under **Maintenance → Open scanner page** — or use the **ekey admin**
   sidebar entry or **Open Web UI** on this add-on's Info tab. No token needed any of
   these ways: Home Assistant has already authenticated you and the Supervisor proxies the
   request. The **ekey admin** entry ("Show in sidebar" on the Info tab) is optional
   since 1.3.2; it was called **ekey daemon** until 1.3.7.

## Options

| Option | Default | What it does |
| --- | --- | --- |
| `serial_port` | *(empty)* | The RS485 device, from a dropdown of what is currently attached. Internal (non-USB) ports appear too. To change it: reselect → **Save** → **Restart** (the device is read at startup). |
| `allow_external` | `false` | Allow connections from other machines on your network. Off means loopback plus the Supervisor's bridge only. **`/api/v1` is unauthenticated** — tick this only on a trusted network, and only deliberately. |
| `api_bind_ip` | *(empty)* | Advanced; leave empty. Serves the REST API on one specific address instead, and wins over `allow_external`. Any value other than `0.0.0.0` replaces the Supervisor's bridge listener, so the sidebar panel and the health watchdog stop working — the log warns when that happens. |
| `require_token` | `false` | Require the API token on the scanner API (`/api/v1`) too, not only on users and automations — as an ekey ESP32 device does. Recommended together with `allow_external`. The integration receives the token automatically; the pages through Home Assistant and the health watchdog keep working. Restart the add-on after changing it. |
| `pairing_key` | *(empty)* | The pairing key of the system the scanner **already belongs to**. Moving a scanner from another Home Assistant, reinstalling the add-on or restoring a backup onto new hardware: enter the old system's key (32 hexadecimal digits, from its **System → Pairing key**) and the scanner is taken over untouched. **Empty is safe too:** the add-on does not touch the scanner and the admin page asks you to choose (see *The scanner has no key here yet* below). A wrong key changes nothing and the page asks what to do. Used once per value; after that the key is kept in `/data/ekey`. |
| `log_request_bodies` | `false` | Write request bodies to the log. They carry user names and fingerprint template hex, and add-on logs are copied into support bundles. Turn it on while debugging, then off. |

## What the sidebar page can do here

**ekey admin** in the sidebar opens the **access log** — the last 100 access and action
events, live. That is the landing page, not a tab. **Settings**, the gear icon in its header,
opens the admin page, and the tabs are there:

| Tab | On the add-on |
| --- | --- |
| Users | Full — add users, enrol a finger with live progress, adopt a fingerprint enrolled on the device itself, delete |
| Actions | LED, webhook (also to a password-protected target, see below), MQTT, KNX group write |
| Automations | Event (`match_ok` / `match_nok` / `touch`) × scope (any finger, or one) → actions, run in the numbered order |
| MQTT / KNX | Full. Settings apply immediately |
| System | Scanner identity, the serial port as a read-only row, **Name & certificate** (host name and service name, shown but not editable here), LED brightness, a read-only clock, a note on where the IP address is set, **Generate new API token**, **Pairing key** (show the key that ties this system to the scanner, see below), **Clear log…** (empties the event ring) and **Scanner firmware** (update the fingerprint scanner, see below) |

The page asks the daemon what it can do (`GET /app/v1/capabilities`) and hides the rest,
so what you see is what this backend can actually run — no tab is offered that would
fail when used.

**Automations run here, not in Home Assistant.** That is the reason they live on the
backend: a recognised finger still fires its actions while Home Assistant is restarting,
updating or broken.

**The actions of an automation run one after another**, in the order of the numbers next to
the ticked actions. Saving keeps that order, and a newly ticked action goes to the end. To
change the order, untick the actions and tick them again in the order they should run. Put
a quick action before a slow one: a webhook to a device that does not answer holds the
actions after it for up to 5 seconds.

Four things the page deliberately does *not* offer in this deployment, because something
else already owns each job:

- **No serial-port picker** — the Supervisor owns the device assignment.
- **No editable name or certificate** — the **Name & certificate** card only shows the host
  name and the service name. Ingress already terminates TLS, the host name belongs to Home
  Assistant, and the container has no avahi to publish a name with.
- **No `gpio` action type** — the host's GPIO lines are not a container's to claim. To
  drive a relay, write a Home Assistant automation on the `ekey_access_granted` event, or
  use the `toggle_relay_on_granted` blueprint that ships with the integration.
- **No IP address, reboot or shutdown controls** — the host is Home Assistant's. Set the
  address under **Settings → System → Network**, and restart the host from **Settings →
  System**.

The daemon is started with `--no-serial-select --no-gpio`, so which product this is can
be read off the process line rather than inferred from the environment.

### Updating the scanner firmware

**Settings → System → Scanner firmware** installs an ekey firmware package
(`TIF_dLine_Fingerprint_V…_cmb_upd_V2.bin`) into the scanner over the RS485 line. Choose the
file, check the version the page shows and press **Install…**. The file stays in your browser;
the add-on only relays it, so nothing is stored.

- It takes about 3–5 minutes (up to about 12 on an older scanner firmware such as V3.0.83) and
  shows progress from 0 to 100 %. Keep the page open and the scanner powered. **Cancel** works
  until the signature check is done (about 92 %); after that the scanner restarts (about 30
  seconds offline) and the page reports the new version.
- If the connection between your browser and Home Assistant drops for a moment during the
  upload, the page waits a few seconds and sends the same part again by itself (up to 8 times).
  A scanner that keeps failing, or a longer break, stops the update with a message; the
  scanner keeps what it has received and you can start the update again.
- Only a **newer** version is accepted. The same or an older package is refused and nothing is
  changed. Users and fingerprints are kept.
- A V3.1.x scanner speaks a newer protocol level than V3.0.x. The add-on learns the level from
  the scanner, so no setting is needed.
- Access events keep being processed during the upload; the green and red LED answers are
  shown as flashing lights, because the scanner's own blue update light would hide the steady
  ones.
- The API is `/api/v1/firmware/…` (start, chunks, missing, state, authorize); the writes need
  the API token. See the daemon's `API_DOCUMENTATION.md`.

### The scanner has no key here yet

The pairing key is stored by the scanner's serial number, not by the USB converter, so changing
the **Serial port** to the same scanner on another converter (Save, Restart) needs no new
pairing: the add-on tries its stored keys and the right one opens it. Only a scanner it has no
working key for (a new installation, or a scanner from another system) gets the window below.
Such a scanner has no pairing key stored. Since 1.3.8 the add-on **does not reset the scanner by itself** in that
case: a scanner that was moved from another system would lose everything. The add-on stays
without a scanner and the admin page opens the window **Set up the scanner** (within about 15
seconds of opening the page; the log page does not show it, open **Admin**). It has the same two
choices as below:

- **The scanner was used before** (another Home Assistant, a reinstall, a backup restore): enter
  that system's pairing key. Nothing is deleted.
- **The scanner is new**, or you do not need what is in it: **Set up as a new system**. It resets
  the scanner and erases the people stored in it (you type the API token to confirm).

To skip the window, type the key into the add-on option **Pairing key** before the first start
(Configuration tab). The add-on hands it to the program once, keeps it in `/data/ekey`, and the
window does not appear.

### A different scanner is connected

A scanner only works with the system that holds its **pairing key**. If the scanner was reset or
re-flashed with the ekey tool, or comes from another system, it no longer opens with the key stored
in the add-on. The add-on keeps running without a scanner, and the admin page opens a window
(within about 15 seconds of opening the page) with two choices:

- **It belongs to an existing system**: type that system's pairing key (its **System → Pairing
  key → Show pairing key**, 32 hexadecimal digits; spaces and a leading `key:` are ignored).
  Nothing is deleted. A wrong key is refused with *"You entered an incorrect key value!"* and
  changes nothing, so you can try again.
- **Set up as a new system**: resets the scanner and **erases the people of the old system**: all
  users and fingerprints, the automations that point to one finger, and the access log. Actions,
  the other automations, MQTT, KNX and the API token are kept. You must type the API token.

The window only appears when the scanner answered but did not accept the key. If it says the
scanner is not waiting for a choice, the problem is elsewhere (cable, serial port, another program
talking to the scanner): fix that first, **do not** choose "new system".

Before 1.3.7 the add-on stayed stuck here and the key file in `/data/ekey` could not be reached
from Home Assistant; this window replaces that. **System → Pairing key → Show pairing key** (it asks
for the API token) shows the current key, so you can note it down before moving the scanner.

### Webhooks to a password-protected device (Shelly)

Put the user name and password into the action's URL:

```
https://admin:YourPassword@192.168.10.163/rpc/Switch.Set?id=0&on=true&toggle_after=3
```

- **The password is safe on the wire and in the log.** The add-on answers the device's
  Digest challenge, so the password is never sent in clear text. When a call fails, the log
  shows it as `***`.
- **Write `https://` directly.** The credentials do not follow an `http://` → `https://`
  redirect.
- **A target that accepts only Basic authentication answers 401.** Remove the credentials
  from the URL, or switch the target to Digest.
- **A `.local` name works too**, for example `https://admin:YourPassword@shelly1minig3-d0cf13c5f700.local/rpc/...`.
  Home Assistant's own DNS answers such names with an IPv6 address the add-on cannot use, so
  the add-on asks the network itself (mDNS). The log then shows a line such as
  `webhook: shelly1minig3-….local is 192.168.10.166 (mDNS; …)`. A name keeps working when
  the device gets a new address. The same applies to an MQTT broker given as `.local`,
  except with TLS verification on: there, write the broker's IP address.

### MQTT with the Mosquitto broker add-on

On the **MQTT** tab:

| Field | Plain | Encrypted (TLS) |
| --- | --- | --- |
| Broker URI | `mqtt://<HA address>:1883` | `mqtts://<HA address>:8883` |
| Username / Password | a login from the Mosquitto add-on's `logins` | same |
| Skip TLS certificate verification | no effect | tick it for a self-signed certificate or when connecting by IP |

For TLS, the Mosquitto add-on needs `certfile` and `keyfile` set and both files present in
Home Assistant's `/ssl` folder. Its log then shows a listen socket on port **8883**.

In the Mosquitto add-on, `password_pre_hashed: true` means the password is already a PBKDF2
hash. With a plain-text password, set it to `false`, or every login is refused as *"not
authorised"* and the add-on logs `invalid PBKDF2 hash supplied`.

The action's *"Topic"* is published exactly as written. The only payload tokens are
`{username}` `{result}` `{apid}` `{finger}` `{ts}`, and anything else in braces is sent
literally. For a JSON payload, quote the text tokens and leave the two numbers bare:

```json
{"user":"{username}","result":"{result}","apid":"{apid}","finger":{finger},"ts":{ts}}
```

## The Home Assistant integration

Install **[ekey module](https://github.com/agrisvi/ekey_module_app)** (the integration) through HACS
(1.3.2 or later) and restart Home Assistant. With this add-on running, **Settings →
Devices & Services** then shows **"ekey add-on found"** — press **Submit**. There is no
token to paste: the add-on hands its API token over through the Supervisor (the log
says `API token handed to Home Assistant (add-on discovery)`).

An entry you made earlier by hand — **Local — ekey-ha-daemon on this host (HTTP)**,
host `127.0.0.1` or `localhost`, port `8080` — is recognised as this add-on and takes
the token over; no second entry is created. Those defaults are correct because this
add-on runs with host networking on purpose.

If you later use **Generate new API token** on the System tab, the old one stops working
immediately — and the add-on announces the new one within about ten seconds, so the
integration reloads with it by itself. Only an older integration (before 1.3.2) still
raises the *"ekey token no longer accepted"* notice, where entering the new token is the
whole fix.

### Where to find the API token

The add-on's log shows only the last four characters, because the Log tab is open to every
Home Assistant admin and log excerpts get pasted into support requests. The whole value
is in two places:

- **The System tab shows it, with or without the integration.** Open the add-on's page
  (**Open Web UI**), **Settings → System → Show current API token**. This is what to use
  when you installed the add-on on its own: the pages themselves need no token, but a few
  actions (*Clear log…*, *Show pairing key…*, *Set up as a new system*) ask you to type it
  as a confirmation, and this is where you copy it from. You must be signed in to Home
  Assistant as an **administrator** to open the page, so use the administrator account.
- **The integration has it.** **Settings → Devices & Services → ekey module →** the
  add-on's entry **→ Configure → API token**. The field shows the token the add-on
  announced, and its last four characters match the log line.
- **The System tab can issue a new one.** **Generate new API token** shows the new
  value once on the page and announces it to the integration. Use this when the
  integration does not have a token: an integration older than 1.3.2, or a log saying
  *Could not announce the API token*. Copy the value into **Configure → API token**.

The file itself is `/data/ekey/app/token` (`0600`), inside the add-on's container.

The integration's **ekey** panel shows this add-on's pages too: **Maintenance →** the
scanner's **Open scanner page**.

## Storage

Everything persists in `/data`, which the Supervisor backs up with the add-on. The
daemon itself writes to `/etc/ekey`; the container symlinks that whole directory to
`/data/ekey` at startup, so both paths name the same files and either one works if you
go looking from a shell.

| Path | Contents |
| --- | --- |
| `/data/ekey/scanners/<serial number>.cfg` | The pairing key of one scanner, filed under the scanner's own serial number (also shown under **System → Pairing key**). The keys of several scanners (the add-on tries up to eight) can be kept side by side; it tries them and uses the one that opens the scanner. Keys of earlier versions (`/data/ekey/<device>.cfg`) are moved here on the first start. If it is lost or no longer fits the scanner, the page offers the choice described under *A different scanner is connected*. |
| `/data/ekey/app/token` | The API token, `0600`. |
| `/data/ekey/app/*.json` | Users, actions, links, MQTT and KNX settings. |
| `/data/ekey/app/events.ring` | The 100-slot log of access and action events, oldest overwritten first. |

The admin page has **no factory-reset button** on this backend (it reports
`factory_reset: false`). To start clean, use the individual controls instead: **Clear log…**
on the System tab empties the event ring, users and fingerprints are deleted from the Users
tab, **Generate new API token** replaces the token, and *Set up as a new system* (above)
does all of it for the people at once. A scanner factory reset requested through the API
(`/api/v1/device/factory-reset`) removes the pairing key and, since 1.3.7, also erases the
users, the per-finger automations and the access log; actions, MQTT, KNX and the token stay.
Since 1.3.8 the add-on restarts without a key afterwards, so you choose in the admin page
(*Set up the scanner*) instead of it pairing the scanner again by itself.

`/data/options.json` is the Supervisor's, not the daemon's. Nothing here writes to it,
which is deliberate: wiping it would take `serial_port` with it and leave an add-on
that will not restart.

## Troubleshooting

| Symptom | Cause |
| --- | --- |
| Add-on stops immediately, log says *No serial device selected* | `serial_port` is unset. Configuration tab. |
| *Failed to obtain persistent key* | Something else is talking to the same scanner. One daemon per scanner — stop the other one. |
| *Failed to obtain session key* and the admin page asks about a different scanner | The scanner no longer opens with the stored pairing key (re-flashed or reset). Use the window: enter the old key, or set up as a new system ([A different scanner is connected](#a-different-scanner-is-connected)). |
| A firmware update stops with *Failed to fetch* | The browser lost the connection to Home Assistant. Since 1.3.7 the page retries by itself; if it still stops, open the page again and start the update again — the scanner keeps the parts it received. |
| Sidebar page loads but the event log never updates | Only possible on a modified config: `ingress_stream` must stay `true`, or the Supervisor buffers the SSE stream. |
| The access-log page says *The device is not answering at this address* | The page got no answer from the add-on. Check that the add-on is running and its log for a restart; when opening the page outside the sidebar by host name, a VPN that sends every name to its own DNS can make the name unresolvable — try the IP address. |
| `unauthorized` while installing | The container image's package visibility. It must be public; the Supervisor holds no registry credentials. |
| Integration connects but shows no users | No API token reached it. Check the log for `API token handed to Home Assistant`; with an integration older than 1.3.2, use **Generate new API token** on the System tab and enter the value it shows under the entry's **Configure → API token** ([Where to find the API token](#where-to-find-the-api-token)). |
| Log says *Could not announce the API token to Home Assistant* | The Supervisor refused the discovery message. The add-on retries every minute; until then, enter the token by hand as above. |
| An SPI RS485 HAT does not appear in the `serial_port` dropdown | The host is missing its device-tree overlay — see below. |

### Using an SPI RS485 HAT instead of a USB converter

An SC16IS75x HAT such as the Waveshare 2-CH RS485 HAT (SKU 17221) works with this add-on
as-is, and switches transmit direction in hardware, so nothing needs configuring on this
side. But the HAT needs a device-tree overlay on **Home Assistant OS itself**, which an
add-on cannot install for you, and until that is loaded there is no device for the dropdown
to offer.

Add these two lines to `/mnt/boot/config.txt` — reachable over debug SSH on port 22222, or
by reading the SD card on another computer — then reboot:

```ini
dtparam=spi=on
dtoverlay=sc16is75x-spi,sc16is752,spi1-1cs,spi1-0,int_pin=24
```

Do **not** use the `dtoverlay=sc16is752-spi1,int_pin=24` line printed in Waveshare's own
instructions. It was deprecated in Linux 6.12 and no longer ships, and current Home
Assistant OS runs 6.12 or newer. On a Raspberry Pi 5, if the overlay still does not take
effect, also add `overlay_prefix=slot-A/overlays/`. On the board, set both DIP switches to
**Full-auto**, and close the 120 Ω jumper only if this is a physical end of the bus.

After the reboot `/dev/ttySC0` appears in the Configuration dropdown like any other port.
Note that this is editing a file Home Assistant OS does not officially expose; in practice
custom lines survive OS updates.

## Third-party software

This add-on's container image contains software from the projects below in addition to
the daemon itself. Most are unmodified builds installed from the Debian archive and
linked dynamically; the three that are not are marked as exceptions in the table.

| Component | Used under | Notes |
| --- | --- | --- |
| [cJSON](https://github.com/DaveGamble/cJSON) 1.7.19 | MIT | **Exception**: compiled directly into the daemon and the scanner library, not installed as a package. Unmodified upstream source. |
| [LX/UI](https://github.com/dativa-lv/lx-ui) 2.3.9 | MIT | **Exception**: not a package either — it is part of the pages themselves. The sidebar and management pages carry its design tokens and its CSS reset inside their own `<style>` block, so the notice travels inside every copy of a page. CSS only: no Vue, no components, no npm dependency. © 2024-present SIA "Dativa". |
| [IBM Carbon icons](https://github.com/carbon-design-system/carbon) | Apache-2.0 | **Exception**: SVG icons inside the pages (header buttons, theme picker), taken from LX/UI's Carbon icon set. © IBM Corp.; LX/UI's MIT grant does not cover them. |
| [GNU libmicrohttpd](https://www.gnu.org/software/libmicrohttpd/) | LGPL-2.1-or-later | The HTTP and SSE server. Dynamically linked, so you may replace it with your own build by substituting the shared library in the image — no relinking needed. |
| [Mbed TLS](https://github.com/Mbed-TLS/mbedtls) | **Apache-2.0** | ECDH and AES-GCM on the scanner link, and the self-signed HTTPS certificate. Upstream offers Apache-2.0 **or** GPL-2.0-or-later; this distribution takes Apache-2.0, so no GPL obligation attaches on its account. |
| [libcurl](https://curl.se/) | curl licence (MIT/X style) | The `webhook` action type. |
| [Eclipse Mosquitto](https://github.com/eclipse-mosquitto/mosquitto) | **BSD-3-Clause** | The `mqtt` action type. Upstream offers EPL-2.0 **or** BSD-3-Clause; this distribution takes BSD-3-Clause, so the EPL's source-availability provisions do not apply. |
| [zlib](https://zlib.net/) | Zlib | Compresses the built-in web pages once at startup. |
| Home Assistant Debian base image | assorted | Debian Bookworm userland; each package carries its own copyright file. |

Where the licence choice is shown in bold, that choice is part of the notice — a reader
should not have to work out which of two sets of obligations applies.

### Reading the full texts

Everything is inside the image. From a terminal on the Home Assistant host:

```bash
docker exec addon_<slug>_ekey_ha_daemon cat /usr/local/share/ekey/THIRD_PARTY_LICENSES
docker exec addon_<slug>_ekey_ha_daemon ls  /usr/local/share/ekey/licenses/
```

`THIRD_PARTY_LICENSES` is the notice itself. The `licenses/` directory holds one file per
package, copied verbatim from that package's own Debian copyright file at image build
time, the full `Apache-2.0` and `LGPL-2.1` texts those files refer to, plus
`installed-versions.txt` recording the exact version each notice belongs to —
a licence naming no version is guesswork the moment Debian ships a new one.

The daemon itself is not covered by any of the above. Its open components are MIT; the
scanner driver (`libekey_scanner.so`) is proprietary and not published in source form.

If something ships in the image and is not named here, that is a defect in this list
rather than a licence you have to guess at — please
[open an issue](https://github.com/agrisvi/ekey_module_addon/issues).
