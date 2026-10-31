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
     token is also printed once, as `App API token (for the Home Assistant integration):
     …`, and stays readable in `/data/ekey/app/token`.
   - `app_pages: serving 3 page(s)` — confirms the add-on's pages will work.
3. Open the pages: in the **ekey** sidebar panel (from the integration), choose this
   add-on's scanner in **Scanner or storage** — or use **Open Web UI** on this add-on's
   Info tab. No token needed either way: Home Assistant has already authenticated you and
   the Supervisor proxies the request. The add-on's own **ekey daemon** sidebar entry
   ("Show in sidebar" on the Info tab) is optional since 1.3.2.

## Options

| Option | Default | What it does |
| --- | --- | --- |
| `serial_port` | *(empty)* | The RS485 device, from a dropdown of what is currently attached. Internal (non-USB) ports appear too. To change it: reselect → **Save** → **Restart** (the device is read at startup). |
| `allow_external` | `false` | Allow connections from other machines on your network. Off means loopback plus the Supervisor's bridge only. **`/api/v1` is unauthenticated** — tick this only on a trusted network, and only deliberately. |
| `api_bind_ip` | *(empty)* | Advanced; leave empty. Serves the REST API on one specific address instead, and wins over `allow_external`. Any value other than `0.0.0.0` replaces the Supervisor's bridge listener, so the sidebar panel and the health watchdog stop working — the log warns when that happens. |
| `require_token` | `false` | Require the API token on the scanner API (`/api/v1`) too, not only on users and automations — as an ekey ESP32 device does. Recommended together with `allow_external`. The integration receives the token automatically; the pages through Home Assistant and the health watchdog keep working. Restart the add-on after changing it. |
| `log_request_bodies` | `false` | Write request bodies to the log. They carry user names and fingerprint template hex, and add-on logs are copied into support bundles. Turn it on while debugging, then off. |

## What the sidebar page can do here

**ekey daemon** in the sidebar opens the **access log** — the last 100 access and action
events, live. That is the landing page, not a tab. **Settings**, the gear icon in its header,
opens the admin page, and the tabs are there:

| Tab | On the add-on |
| --- | --- |
| Users | Full — add users, enrol a finger with live progress, adopt a fingerprint enrolled on the device itself, delete |
| Actions | LED, webhook (also to a password-protected target, see below), MQTT, KNX group write |
| Automations | Event (`match_ok` / `match_nok` / `touch`) × scope (any finger, or one) → actions |
| MQTT / KNX | Full. Settings apply immediately |
| System | Scanner identity, the serial port as a read-only row, LED brightness, a read-only clock, **Generate new API token**, and a control to clear the event ring |

The page asks the daemon what it can do (`GET /app/v1/capabilities`) and hides the rest,
so what you see is what this backend can actually run — no tab is offered that would
fail when used.

**Automations run here, not in Home Assistant.** That is the reason they live on the
backend: a recognised finger still fires its actions while Home Assistant is restarting,
updating or broken.

Three things the page deliberately does *not* offer in this deployment, because something
else already owns each job:

- **No serial-port picker** — the Supervisor owns the device assignment.
- **No device-name / certificate card** — ingress already terminates TLS, and the
  container has no avahi to publish a name with.
- **No `gpio` action type** — the host's GPIO lines are not a container's to claim. To
  drive a relay, write a Home Assistant automation on the `ekey_access_granted` event, or
  use the `toggle_relay_on_granted` blueprint that ships with the integration.

The daemon is started with `--no-serial-select --no-gpio`, so which product this is can
be read off the process line rather than inferred from the environment.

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

Install **[ekey module App](https://github.com/agrisvi/ekey_module_app)** through HACS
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

The integration's **ekey** panel shows this add-on's pages too: choose its scanner in
**Scanner or storage**.

## Storage

Everything persists in `/data`, which the Supervisor backs up with the add-on. The
daemon itself writes to `/etc/ekey`; the container symlinks that whole directory to
`/data/ekey` at startup, so both paths name the same files and either one works if you
go looking from a shell.

| Path | Contents |
| --- | --- |
| `/data/ekey/<device>.cfg` | The per-device pairing key. Losing it means re-pairing the scanner. |
| `/data/ekey/app/token` | The API token, `0600`. |
| `/data/ekey/app/*.json` | Users, actions, links, MQTT and KNX settings. |
| `/data/ekey/app/events.ring` | The 100-slot log of access and action events, oldest overwritten first. |

There is **no factory reset** on this backend — the page reports
`factory_reset: false` and offers no such control. To start clean, use the individual
controls instead: **Clear log…** on the System tab empties the event ring, users and
fingerprints are deleted from the Users tab, and **Generate new API token** replaces
the token.

`/data/options.json` is the Supervisor's, not the daemon's. Nothing here writes to it,
which is deliberate: wiping it would take `serial_port` with it and leave an add-on
that will not restart.

## Troubleshooting

| Symptom | Cause |
| --- | --- |
| Add-on stops immediately, log says *No serial device selected* | `serial_port` is unset. Configuration tab. |
| *Failed to obtain persistent key* | Something else is talking to the same scanner. One daemon per scanner — stop the other one. |
| Sidebar page loads but the event log never updates | Only possible on a modified config: `ingress_stream` must stay `true`, or the Supervisor buffers the SSE stream. |
| The access-log page says *The device is not answering at this address* | The page got no answer from the add-on. Check that the add-on is running and its log for a restart; when opening the page outside the sidebar by host name, a VPN that sends every name to its own DNS can make the name unresolvable — try the IP address. |
| `unauthorized` while installing | The container image's package visibility. It must be public; the Supervisor holds no registry credentials. |
| Integration connects but shows no users | No API token reached it. Check the log for `API token handed to Home Assistant`; with an integration older than 1.3.2, enter the token from the log under the entry's **Configure → API token**. |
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
linked dynamically; the two that are not are marked as exceptions in the table.

| Component | Used under | Notes |
| --- | --- | --- |
| [cJSON](https://github.com/DaveGamble/cJSON) 1.7.19 | MIT | **Exception**: compiled directly into the daemon and the scanner library, not installed as a package. Unmodified upstream source. |
| [LX/UI](https://github.com/dativa-lv/lx-ui) 2.3.2 | MIT | **Exception**: not a package either — it is part of the pages themselves. The sidebar and management pages carry its design tokens and its CSS reset inside their own `<style>` block, so the notice travels inside every copy of a page. CSS only: no Vue, no components, no npm dependency. © 2024-present SIA "ZZ Dats". |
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
time, plus `installed-versions.txt` recording the exact version each notice belongs to —
a licence naming no version is guesswork the moment Debian ships a new one.

The daemon itself is not covered by any of the above. Its open components are MIT; the
scanner driver (`libekey_scanner.so`) is proprietary and not published in source form.

If something ships in the image and is not named here, that is a defect in this list
rather than a licence you have to guess at — please
[open an issue](https://github.com/agrisvi/ekey_module_addon/issues).
