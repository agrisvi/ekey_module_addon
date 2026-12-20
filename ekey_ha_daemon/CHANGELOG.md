# Changelog

The Supervisor shows this file when an update is available, so each entry answers
one question: should I install this, and does anything change for me afterwards?

## 1.3.9

- **New: "Decide later" in the window that asks about the scanner.** When the add-on finds a
  scanner it holds no key for, the admin page opens **Set up the scanner** over everything,
  although typing the API token for "new system" needs the System tab behind it. The window can
  now be closed with **Decide later** (or Esc); the scanner is not touched, and a banner at the top
  of the page offers **Choose…** until you have decided. **Does anything change for you?** Nothing
  to do; the window opens as before.

- **New: "Delete all" for fingerprints that belong to no user.** After a new system or a scanner replacement the scanner can still hold many fingerprints with no user, and each had to be deleted one by one. The Users tab now has one **Delete all (N)…** button for them, with a confirmation. **Does anything change for you?** Nothing to do; the button only appears when there are such fingerprints.

- **Fixed: "Add user" and "Enroll fingerprint…" on the admin page looked active but did nothing.** Without a typed name "Add user" ignored the click, and with no user "Enroll fingerprint…" put its hint far below the page, under a long list of unassigned fingerprints. The buttons are now greyed out until they can work. **Does anything change for you?** Nothing to do; type a name first, then "Add user", then "Enroll fingerprint…".

- **New: people are kept per scanner, so replacing the scanner no longer wipes them or mixes them up.** Every user's fingers and every per-finger automation remember the serial number of the scanner they were enrolled on, and each access-log row says which scanner it came from. When you set the add-on up as a new system with another scanner, the earlier scanner's people are no longer deleted: they stay as *inactive* (they open nothing on the new scanner) and the Users tab gets a "People of a previous scanner" card where you can delete them or move them to the new scanner (their fingerprints then come back from the Home Assistant integration's database, so nobody enrols again). The log page shows the scanner next to a name once rows from more than one scanner exist. **Does anything change for you?** Nothing to do for an existing setup: your current users are adopted by the scanner that is connected on the first start. Only a scanner replacement behaves differently, as described.

- **Fixed: a failed connection now says what the line did instead of going straight to the
  pairing question.** The add-on counted any frame it received as "the scanner answered". It now
  ignores a frame that is only a copy of its own request (some RS-485 converters send what they
  transmit back to the receiver) and tells three cases apart: a scanner that answers but does not
  accept the key (the *Set up the scanner* window, as before), damaged frames (check the A/B wires
  and other bus masters), and silence (wrong converter, no power). **Does anything change for
  you?** Nothing to do. A line that is damaged or silent now shows that in the log instead of a
  pairing question. This was not seen on every converter: it was an echo of this kind on one test
  converter once, and could not be reproduced afterwards.

- **Fixed: the add-on's admin page accepted any text as "the API token" and then showed that
  text as the real one.** Opened from the sidebar, the page lets you in whatever you type
  (Home Assistant has already identified you), but it kept what you typed — or a value left
  over from another scanner's page — and "Show token" displayed it. Actions that ask you to type
  the token (setting up the scanner as a new system, showing the pairing key, clearing the
  log) compare it with the real one, so they were refused with "token confirmation required".
  The page now asks the add-on for the real token and no longer needs one typed.
  **Does anything change for you?** Nothing to do. "Show token" now shows the real token, and
  the confirmations accept it.
- **Changed: the scanner's pairing key now follows the scanner, not the USB converter.** Before,
  picking another converter (or the same one under another name) made the add-on think it was a
  new scanner and ask for the old system's key. Now the add-on tries the keys it has stored and
  recognises the scanner by its serial number. **Does anything change for you?** Changing the
  **Serial port** in Configuration (Save, Restart) brings the same scanner up by itself, with no
  question. A different scanner on that port still asks, and nothing is deleted. Existing keys
  are moved over automatically on the first start; no action needed.
- **Fixed: a scanner that does not answer is no longer reported as "key does not match".** A
  cable or converter fault now says so in the log instead of opening the pairing question.

## 1.3.8

- **Changed: the add-on's sidebar entry is now called "ekey admin"** (it was "ekey daemon"), so
  the two entries say what they are for: **ekey** for users and fingerprints, **ekey admin**
  for the log, actions, automations and settings. **Does anything change for you?** Only the
  name in the sidebar; the Supervisor applies it when the add-on is updated.
- **Fixed: a fresh add-on no longer resets a used scanner by itself.** Without a stored pairing
  key the add-on used to pair from scratch, and that erases the scanner. That wiped a scanner
  moved from another system. Now the add-on leaves it alone and the Admin page opens **Set up the
  scanner**: enter the old system's pairing key (nothing is deleted) or set it up as a new
  system (you type the API token). **Does anything change for you?** Yes, on a new installation, a
  new USB converter or after a factory reset: open **Admin** and choose once. A scanner that is
  already paired is not affected.
- **New: option "Pairing key of an existing scanner".** Type the old system's key in the
  Configuration tab before the first start and the scanner is taken over untouched, without the
  window. Empty is safe: the window is shown instead.
- **New: System → Show current API token**, so you can read the token you need for the typed
  confirmations without the integration (sign in to Home Assistant as an administrator).

## 1.3.7

- **New: a scanner that was reset or re-flashed no longer leaves the add-on stuck.** The add-on
  keeps a pairing key for the scanner; when the scanner no longer matches it (for example after
  updating it with the ekey tool), the add-on used to show "no scanner" and the only cure was
  deleting a file you cannot reach from Home Assistant. Now the admin page asks: **enter the old
  system's pairing key** (nothing is deleted) or **set up as a new system**, which resets the
  scanner and erases the old users, fingerprints, per-finger automations and the access log (you
  type the API token to confirm). **System → Pairing key** shows the key so you can note it down.
  **Does anything change for you?** Only when such a scanner is connected: you will see the
  choice. Nothing changes for a scanner that is already paired.
- **Fixed: the factory reset left the users behind.** After a reset the users stayed with all
  their fingers marked "missing on scanner". It now erases users, per-finger automations and the
  access log too. **Does anything change for you?** Only if you use the factory reset.
- **Fixed: a scanner firmware update could stop at 99 %.** The page now reads the new version
  fresh. **Does anything change for you?** No.
- **Fixed: a firmware update on an older scanner firmware could stop halfway with "Failed to
  fetch".** Such an update takes about 12 minutes; if the browser lost the connection to Home
  Assistant for a moment, it gave up. The page now tries again by itself. **Does anything change
  for you?** No; only a long update is more reliable.

## 1.3.6

- **New: update the scanner's firmware from the add-on's admin page** (System → Scanner
  firmware, with a progress window). Only ekey-signed packages work, only a newer version than
  the installed one is accepted, and a short interruption on the cable is retried by itself.
  **Does anything change for you?** Nothing until you use it. An update takes 3–5 minutes, the
  scanner restarts once, and users and fingerprints are kept. Scanners on firmware V3.1 are now
  recognised automatically. While an update runs, the green and red result lights flash
  instead of lighting steadily.

## 1.3.5

- **Fixed: the access log could show "The log could not be loaded" and nothing else.** It
  happened once an automation ran three or more actions: the stored log entry was too long,
  was cut off, and one cut entry broke the whole page. Long entries are now shortened
  properly, and entries cut by an earlier version are shown again with "actions not
  recorded". **Does anything change for you?** No. The log works again by itself after the
  update.

- **Fixed: saving an automation could change the order of its actions.** The actions in an
  automation run one after another, but the form saved them in the order of the Actions tab,
  not in the order they had. A relay placed before a slow webhook could end up behind it
  again and then switch seconds late. The form now keeps the order, numbers the ticked
  actions by run position, and adds a newly ticked action at the end. The GPIO action's pulse
  field also shows its 10 s maximum and refuses more. **Does anything change for you?** Open
  each automation once and check the numbers. If the order is not what you want, untick the
  actions and tick them again in the order they should run, then save.

- **The log no longer shows the whole API token.** Up to 1.3.4, every start printed it in
  full on the Log tab, which every Home Assistant admin can open and which ends up in
  support requests. The log now shows only the last four characters: `API token ends in
  ...3f9a`. The integration still receives the token by itself. **Does anything change for
  you?** Only if you copied the token from the log. Read it in Home Assistant under the ekey
  entry's **Configure → API token** instead. Or use **Generate new API token** on the
  System tab, which shows the new value once and hands it to the integration. See "Where to
  find the API token" in the documentation.

- **Fixed: a webhook to a `.local` name, such as `https://…@shelly1minig3-….local/…`,
  failed with "Couldn't connect to server".** Home Assistant's DNS answers `.local` names
  with only an IPv6 link-local address, which cannot be dialled. The add-on now asks the
  network for the device's IPv4 address itself, as the ESP32 does. An MQTT broker given as
  `.local` gets the same fix, unless TLS verification is on. A failed webhook now also logs
  the reason, for example "Failed to connect to … port 443 after 2 ms: Network is
  unreachable", instead of only the category. **Does anything change for you?** No. A URL
  with an IP address works as before. You can switch back to the device's name, which keeps
  working when its address changes.

- **The System tab says where the IP address is set.** The standalone daemon got an IP
  address card and Reboot / Shutdown buttons in this release. The add-on does not offer them,
  because the host belongs to Home Assistant. Instead, a short note points to **Settings →
  System → Network**. The licence notices are complete as well: the page icons (IBM Carbon,
  Apache-2.0) are credited, and the image carries the full Apache-2.0 and LGPL-2.1 texts.
  **Does anything change for you?** No.

## 1.3.4

- **Webhooks can switch a password-protected Shelly.** Put the user name and password in the
  action's URL, for example
  `http://admin:YourPassword@192.168.10.163/rpc/Switch.Set?id=0&on=true&toggle_after=3`.
  The password is never sent in clear text, and the add-on log shows it as `***` when a call
  fails. Write `https://` into the URL rather than relying on the Shelly to redirect from
  `http://`, because the password does not follow a redirect. **Does anything change for
  you?** Only if a webhook target accepts nothing but Basic authentication. It now answers
  401, so remove the credentials or switch the target to Digest.

- **Fixed: a Shelly with a password answered every second finger with "429 Too Many
  Requests".** The add-on now reuses the Shelly's login nonce between calls instead of asking
  for a new one each time. **Does anything change for you?** No. Over `https://` the relay
  also switches a little faster.

- **Fixed: "Enrollment in progress" stayed on screen after the scanner had already given up.**
  A reading lost while the finger was on the sensor ends the enrollment on the scanner. The
  page now says so at once instead of waiting two minutes. Enrol the finger again.

- **Confirmations and error messages match the page.** They used to be the browser's own grey
  box ("… says"), which ignored the dark and high-contrast themes. They are now part of the
  page, and the button says what it will do, for example "Delete user" or "Reboot".

- **Fixed: copying fingerprints from Home Assistant could report several as "not on the
  scanner" after one slow answer.** A late answer from the scanner was taken as the answer to
  the next command, and every later one shifted by one. Answers meant for an earlier request are
  now dropped. Re-run a copy that showed such skips.
- **Fixed: a finger on the scanner during a copy could stall a request for 15 seconds.** A read
  the scanner does not answer now fails at once, and Home Assistant offers it for retry.
- **The add-on log has one `audit:` line per action.** It says who did what and when: Home
  Assistant, the admin page or a direct API call, with the address, the result and the duration.
  Routine reads are left out.

- **Deleting a user shows how far it has got.** With ten fingerprints it takes about 25
  seconds, and the page used to show nothing meanwhile. It now counts down fingerprint by
  fingerprint, and the user card stays locked until the scanner has confirmed the result.
- **Fixed: after a refused action save, every later save failed too.** The page kept the
  refused action and sent it again with every save. It now drops it.
- **The access log reads better on a phone.** The Time column shows the time with the date
  underneath instead of one long line, so the name and the actions next to it are no longer
  squeezed onto three lines. Nothing changes on a wider screen.
- **Fixed: touching the scanner while fingerprints were being copied mixed them up.** From
  the touch on, every fingerprint read returned the one read before it (the log said
  `response ID … does not match the outstanding request ID …`), so a copy could store a
  template under the wrong finger. A touch is now reported as an access event and the read
  keeps waiting for its own answer; an answer meant for an earlier read is discarded.
  Re-copy anything copied while this happened.

## 1.3.3

- **Copying fingerprints between scanners and listing them is faster.** Reading a
  fingerprint template from the scanner took about 4 seconds, because each of its parts
  was fetched half a second apart; the parts now follow each other as fast as the scanner
  delivers them. The fingerprint list (and the scanner's own log) benefit the same way.
  When nothing is happening, the scanner is polled exactly as before.
- **A clearer message when the access-log page cannot reach the backend.** It used to say
  "The app is in configuration mode." for any failed request, which was misleading; it now
  says the backend is not answering at this address and what usually causes that.
- **Editing a user is easier with several fingerprints.** The user window is wider and shows
  each fingerprint on one line (finger number and Delete side by side), so all of them fit
  without scrolling. It no longer moves a fingerprint to another user: delete it and enrol
  the finger again for that user. The users list also shows each finger on a single line.

## 1.3.2

- **Home Assistant picks up the API token by itself.** The add-on now hands its token to
  the ekey integration through the Supervisor, so there is nothing to copy out of the
  log. With no ekey entry yet, Home Assistant offers **"ekey add-on found"** under
  Settings → Devices & services — press Submit. An entry you already have takes the
  token over and reloads, and so does it whenever you regenerate the token on the
  System tab. Needs ekey integration 1.3.2 or later.
- **The add-on's page now opens inside the ekey panel.** Choose the add-on's scanner in
  the ekey sidebar panel's "Scanner or storage" list. The separate **"ekey daemon"**
  sidebar entry is no longer needed: switch it off under this add-on's Info tab →
  "Show in sidebar" if you like.
- **New option: "Require the API token everywhere"** (`require_token`, off by default).
  On, the scanner API (`/api/v1`) asks for the API token too, the way an ekey ESP32
  device does — recommended together with "Allow connections from other machines".
  The ekey panel, the integration and the health watchdog keep working. Takes effect
  after a restart of the add-on.
- **Pages open faster.** The access log and management pages are sent compressed (about
  a third of their size), and a browser that already has the current page gets a short
  "unchanged" answer instead of the whole page again. The fingerprint list and the
  scanner details are kept for a short while, so opening the Settings page no longer
  waits for the scanner each time; any change to the scanner refreshes them at once.
- The **System tab** loads the device settings before the scanner details, instead of
  both at once.
- The **Documentation** tab's third-party table now names zlib, which compresses the
  pages.

## 1.3.1

- **Live updates on the access-log and admin pages are steadier.** The pages now check
  for news every two seconds (twice a second while you enrol a finger) instead of
  keeping a stream open, so several tabs can follow the log at once, a page that was in
  the background catches up as soon as you return to it, and enrolment progress no
  longer depends on that stream staying connected. Home Assistant's own event feed is
  unchanged — nothing to do after updating.
- **Event numbers keep counting after you clear the log and restart the add-on**, instead
  of starting again at 1.

## 1.3.0

- **One version number for every ekey product, starting at 1.3.0.** The add-on, the
  Linux daemon and the ESP32 device now share a version, so the same number means the
  same code everywhere. The admin page's **System** tab has a new **Software** card
  showing the version, build date and platform. Quote these when you report a problem.
  The scanner's own firmware is now labelled **"Scanner firmware"** (it was "SW
  version"), so the two are not confused.
- **MQTT actions can now connect to a TLS broker.** Set the broker URI to
  `mqtts://<host>:8883` on the MQTT tab — for example the Mosquitto add-on's TLS port
  when it has a certificate. The broker's certificate is checked by default; tick "Skip
  TLS certificate verification" only for a trusted local broker on a self-signed
  certificate. Plain `mqtt://` brokers work exactly as before.
- **"Skip TLS certificate verification" on a webhook action now takes effect.** It was
  shown but ignored, so a webhook to a local `https://` server with a self-signed
  certificate always failed. Leave it unticked for any public or properly certified URL.
- **Hardened two edge cases that needed deliberate misuse to reach.** A webhook or MQTT
  action whose body/topic includes `{username}` (or another substitution) now safely
  encodes what gets inserted instead of copying it in raw, so a crafted name can no
  longer break a webhook's JSON body or restructure an MQTT topic. And a settings/users/
  actions/links document is now rejected if it is far more deeply nested than any real
  one needs to be, instead of being parsed regardless. Nothing changes about how you use
  the add-on, and no action is needed.
- **The access log no longer shows a deleted user as if they were still enrolled, and
  stops calling an unknown fingerprint "Granted".** Delete a user (or one of their
  fingers) and their past rows kept showing the name — right for a log, misleading about
  the device — so the **Who** column now adds **· deleted** to those rows. And a scan the
  sensor recognised but that belongs to *no* user used to show a bare fingerprint id next
  to a green **Granted**, which reads as though somebody authorised had opened the door;
  such a row now reads **· no user** and **Denied**. Both marks are explained under the
  table and on hover. Nothing about what is stored or published changes — this is how the
  page reads what was already there, so your existing 100 rows are re-read correctly too.

## 1.2.9

- **The first finger scan after a restart now reaches MQTT.** If you drive anything over
  MQTT — a Shelly relay, a light, a Home Assistant automation — the very first access
  event after the add-on started, or after you saved the MQTT tab, was silently lost: the
  add-on only opened the broker connection when it had something to send, and the send
  happened a fraction of a second before the broker had answered. The log showed
  `publish … failed: The client is not currently connected` and the door did not open;
  scanning again worked. The connection is now established at startup, so there is
  nothing to race.

  If your broker is genuinely unreachable, an action now gives up after one second rather
  than hanging the scanner — and, new in this release, **a broker that rejects your
  username or password says so in the log.** Until now that produced no message
  whatsoever, which made a typo in the MQTT tab almost impossible to find.
- **KNX can now go straight onto the bus, without a KNX IP Router.** The KNX tab has a
  new **Connection method**: keep *Over the network* (KNXnet/IP routing, what you have
  today) or choose *Directly attached module* for a Weinzierl KNX BAOS module wired to the
  Raspberry Pi's own UART — a kBerry 838, for instance.

  Two things are better that way. There is no router to buy or configure, and a write is
  **acknowledged**: the module confirms the bus took the telegram, so a ✓ in the event log
  finally means what it looks like it means. A routed write cannot report that at any
  price.

  One thing is different, and it is the reason this is a deliberate choice rather than
  something automatic: an attached module addresses **datapoint numbers**, not group
  addresses, because ETS owns the mapping from a datapoint to the group address it writes
  to. So actions name "datapoint 5" instead of "1/2/3", and the action editor switches
  which field it shows to match. Nothing is lost switching back and forth — both are
  stored — and existing routed setups are untouched: the default is unchanged, and a
  settings document saved before this release still means exactly what it did.

  If the module says nothing, the two usual causes are the Raspberry Pi's serial console
  still owning the UART, and a missing `dtoverlay=disable-bt` on a Pi 3/4. Both are named
  in the log rather than left to guesswork.
- **The pages have been restyled, and they are no longer always dark.** The access log and
  the admin panel now follow the LX/UI design system: square corners, flat cards separated
  by a hairline rather than a shadow, a deeper blue, and text fields drawn as a single
  underline instead of a full box.

  The change you will notice first is the colour. A new control in the page header — the
  half-filled circle beside *Settings* — opens a small panel with four choices.
  **Automatic** follows your device's own light/dark setting and is the new default, so on
  a machine set to light these pages will now be light. **Light** and **Dark** pin one
  regardless. If you preferred how this looked before, pick *Dark* once; the choice is
  remembered in that browser.

  The fourth, **Contrast**, is a black-and-yellow high-contrast theme for anyone who needs
  one. It is only ever chosen deliberately — nothing infers it for you.

  One limitation worth knowing: a page shown through Home Assistant's sidebar cannot read
  which theme you have set *in Home Assistant*, because ingress does not expose it. So if
  your HA theme and your device setting disagree, set the page's own theme once and it will
  stay put.
- **MQTT tab restored** in the admin page. Broker settings, and the "MQTT publish"
  action type, are available again after having been temporarily hidden.
- **Serial port selection fixed** for a real USB adapter. The saved selection is now
  also matched against its `/dev/serial/by-id` alias, not just the raw device node —
  before, the "Change the serial port" dropdown could pre-select correctly on one host
  and come up completely blank on another, depending on whether udev happened to give
  that port a by-id alias (it does for essentially every USB-to-RS485 converter).
- **An automation left with no actions can be edited again.** Deleting an action from the
  Actions tab also removes it from every automation that used it, which can leave an
  automation with none at all. Opening one of those to change its trigger or its scope then
  ran into "Select at least one action" and would not save, even though nothing about the
  action list was being changed. Editing now saves. Creating a *new* automation with no
  action is still refused, since it would do nothing at all. Such an automation is listed as
  *(no actions)* instead of an empty arrow.
- The webhook and MQTT action forms gained a "skip TLS certificate verification"
  checkbox, carried over from the shared admin page. It has **no effect on this
  add-on**: its webhook client is always verified against the system trust store, and
  its MQTT client refuses an `mqtts://` broker outright rather than connect to one
  unverified — both by design, unrelated to this checkbox.
- The **Documentation** tab's third-party software table now also names LX/UI (MIT,
  © SIA "ZZ Dats"), whose design tokens and CSS reset the pages carry. The full notice
  ships in the image as before, at `/usr/local/share/ekey/THIRD_PARTY_LICENSES`, and also
  travels inside each page itself.

## 1.2.8

- **Option labels and help text.** The Configuration tab used to show the raw schema
  keys with no explanation. Every option now has a name and a description —
  including what `allow_external` actually exposes, which the key name does not say.
- **Fixed the health watchdog.** The probe URL used the `[PORT:8080]` placeholder,
  which the Supervisor substitutes from a `ports:` mapping — and this add-on
  deliberately has none, so there was nothing to resolve it against. It now uses the
  literal port, which `host_network: true` fixes anyway.
- Added this changelog.

No image change: 1.2.8 is 1.2.7's daemon with corrected add-on metadata.

## 1.2.7

- **New option: "Allow connections from other machines" (`allow_external`).** Ticking
  it serves the REST API on every interface. It replaces typing an address into
  `api_bind_ip` for the common case, and is not the same thing: `allow_external`
  binds `0.0.0.0`, which keeps the Supervisor bridge — and therefore the sidebar
  panel and the watchdog — working, while a single LAN address in `api_bind_ip`
  replaces that listener and breaks both.
- `api_bind_ip` still works and still takes precedence, and now warns in the log when
  its value costs you ingress.
- **`/api/v1` remains unauthenticated.** Allowing external connections puts
  fingerprint enrol/delete and the system endpoints on your network with no token in
  front of them. Firewall the port.

## 1.2.6

- Documentation for SPI RS485 HAT support.

## 1.2.5

- Sidebar entry renamed to **ekey daemon** with its own icon, so it no longer
  collides with the ekey integration's panel — both used to be called "ekey" with the
  same icon and went to different pages.

## 1.2.4

- **Dropped `armv7`.** Home Assistant is retiring 32-bit ARM and the Supervisor now
  raises a repair notice for add-ons that offer it. `aarch64` covers every Pi that
  can run HA OS. If you are somehow on a 32-bit install, this version will not appear.
- Logging goes to syslog only.

## 1.2.3

- `startup: services`, so the daemon is listening before Home Assistant Core sets up
  its config entries. Previously every boot began with the integration failing its
  first connection and retrying.
- Protocol tracing added for diagnosing scanner link problems.

## 1.2.2

- Better error handling and logging in the container entrypoint.

## 1.2.1

- Maintenance release.

## 1.2.0

- Admin page gains the actions, automations, MQTT and KNX tabs.

## 1.1.0

- The REST API and web pages from the ESP32 firmware ported to the daemon.

## 1.0.0

- First release.
