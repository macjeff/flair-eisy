# Flair

NEW in 4.1: Now supports UD Mobile and Alexa direct alerts (requires the [Alexa Devices plugin](https://github.com/macjeff/alexa-devices-eisy)).

Connects your Flair smart vents, rooms and home settings to the eisy through Flair's official cloud API. Your Flair devices must already be set up in the Flair app. This plugin does not talk to the vents directly; everything goes through Flair's cloud, so it needs internet and a Flair account.

**Warning, please read:** the vent nodes can open and close your vents. Closing too many can stress your heating and cooling system, so keep enough of them open. Flair's own schedules may move a vent again after you change it. The plugin asks Flair for updates every few minutes on purpose, to stay inside Flair's limits. This is not an official Flair product.

**Had the old Flair plugin (3.0.1)?** It was reported to stop working after Flair changed how plugins sign in. Version 4.0 uses the new sign-in and the same Client ID and Secret settings. The nodes are new: change your programs to use them, then delete the old nodes. Puck readings, and setting room temperature or home and away mode, are not included.

**Setup**
1. In the Flair app (or my.flair.co), go to Account Settings, scroll to the bottom to Developer Settings, and copy the Client ID and Client Secret. If you see a "Generate App Credentials" button, tap it once and copy the values.
2. Install the plugin, open its configuration page, and paste them into `client_id` and `client_secret`, without spaces. Type them in yourself; they are stored in the plugin's own settings.
3. Restart the plugin. Nodes appear after the first check.

**Nodes**
- **One vent status node per vent**, named exactly like the vent in Flair: online (True or False), percent open, battery volts and battery OK or Low, minutes since the last check-in, Flair's inactive flag, and the room's temperature, humidity (shows N/A when the room sensor has none), setpoint, heat or cool mode, what Flair currently wants, manual setpoint, active, preheat or precool, occupancy mode, and the away limits. Commands: Open, Close, Set Open (0-100%).
- **Flair Vents Summary:** how many vents are offline, how many have low batteries, and how many are monitored.
- **Flair Home:** home mode (heat, cool or automatic), the home setpoint, Flair mode, home or away, away temperature limits, and preheat or precool.
- **Flair Room nodes:** the temperature of each room, and the humidity for rooms where Flair reports one.
- **Flair Controller:** connection Status, and a **Restart Plugin** command so a program (or UD Mobile) can restart the plugin.

A vent counts as offline when it has not checked in for an hour, and its battery as Low after two checks in a row below two volts. You can change both with the optional settings below.

**Connection lost:** if the plugin cannot sign in to Flair or a request to Flair fails (no internet, Flair is down, or the client_id and client_secret are wrong or empty), it shows a message on its page, "Flair: connection lost, restart plugin", with the usual count next to the plugin in the list, and the controller Status turns Not Connected. Both clear by themselves after the next successful check, which comes every few minutes. If you clear the message, it stays cleared while that same problem continues.

**Settings:** `offline_minutes` (default 60) and `low_volts` (default 2.0). Restart the plugin after changing settings.



**Good to know:** filing the nodes into folders (for example by room) is up to you; the plugin never moves them. Node names follow your Flair names.

## Phone alerts (UD Mobile)

Supports direct UD Mobile alerts, with no program to write: vents going offline, low vent batteries and the connection to Flair being lost. Off until you turn them on.

1. On your phone, install the UD Mobile app, sign in to this eisy and allow notifications.
2. In this plugin's Configuration, add a custom parameter named `phone_alerts` with the value `yes`, and Save.
3. Optional: to alert one UD Mobile group only, add `alert_group` with the group's name exactly as UD Mobile shows it.
4. Optional: add `alert_skip` with the alerts you do not want, separated by commas: offline, battery, connection.
5. Reload the eisy page, open the Flair Controller node and press **Send Test Alert**.

## Alexa alerts

Supports Alexa alerts (requires the Alexa Devices plugin): your Echo or speaker group says the same alerts. Off until you turn them on.

1. Install **Alexa Devices**, version 2.2 or newer (2.1 works with Echo numbers only), from the eisy plugin store, and sign it in to Amazon. Page: https://github.com/macjeff/alexa-devices-eisy Forum: https://forum.universal-devices.com/topic/47873-alexa-devices-21-speaks-for-other-plugins/
2. In this plugin's Configuration, add `alexa_alerts` with the value `yes`, and Save.
3. Choose the Echo (optional): see **Pick which Echo speaks** below. Leave `alexa_device` empty and every Echo speaks.
4. Optional: `alexa_message` for your own wording, with {what} where the alert goes. Start it with `[announce]` for a chime.
5. Press **Send Test Alert**. The Echo says it within a few seconds.

- **alexa_device**: which Echo or speaker group speaks. Leave it empty and every Echo speaks. To use one, type its **name** (for example `Kitchen`) or its **number** (for example `5`). Capitals, spaces and apostrophes do not matter: `Jeffs office` finds Jeff's office. Names need Alexa Devices 2.2 or newer. See "Pick which Echo speaks" below for how to find the name and the number.

### Pick which Echo speaks

By default every Echo speaks. To use just one:

1. In eisy-ui, open the **Alexa Devices** plugin and click its **Announcements** node.
2. Press **Set Target**. The list shows every Echo and speaker group with its number, like **Kitchen (5)** or **Jeffs office (11)**. Do not choose one; just read it and close the list.
3. Open this plugin's **Configuration** page, add the setting **alexa_device**, and type the name (`Kitchen`) or the number (`5`). Press **Save**.
4. Press **Send Test Alert** on this plugin's controller node and listen. The Echo you picked should speak.

Good to know:
- A name or a number both work. Names are easier to read; numbers are shorter.
- If two Echos have similar names, type the whole name. A name that fits two Echos is refused, and the log says so.
- If the name matches no Echo, nothing is spoken and the log says "no Echo called ...". Check the spelling against the Set Target list.
- Speaker groups work too, so one group can reach many Echos.
- If you ever delete and reinstall Alexa Devices, names keep working, but numbers might change. Check the Set Target list again.
- To pick the Echo for one message only, start `alexa_message` with `[device Kitchen]` or `[device 5]`. Start it with `[announce]` for the announcement chime. You can use both: `[device Kitchen] [announce] Heads up. {what}`.

`alert_skip` applies to both. Alerts are checked once a minute, starting a few minutes after the plugin starts. They are extra notice only.

## Plugin notices

The messages this plugin shows on its own page about a problem (a failed sign-in, a lost connection and the like) can also alert you. Each is a separate setting, off until you add it: add a custom parameter named `Alert on plugin problem to UD Mobile` with the value `yes`, and/or one named `Alert on plugin problem to Alexa` with the value `yes`, then Save. Optional: `notice_group` sends the UD Mobile ones to another group than `alert_group`. Each problem is sent once, when it first appears.

## Settings (configuration page)

**Read first:** this plugin can open and close your vents through Flair's cloud. Closing too many can stress your heating and cooling system, and Flair's own schedules may move a vent again after you change it.

- **client_id** and **client_secret**: from the Flair app (or my.flair.co): Account Settings, scroll to the bottom to Developer Settings, and copy the values shown. If you see a "Generate App Credentials" button, tap it once and copy the values it shows you. Paste each value without spaces and type them in yourself.
- **offline_minutes** (optional): minutes without a check-in before a vent counts as offline. Default 60.
- **low_volts** (optional): the total battery voltage below which a vent's battery counts as Low (after two checks in a row). Default 2.0.

The plugin asks Flair for updates every few minutes and reuses its access token until it expires, to stay inside Flair's limits. Restart the plugin after changing settings.

**Connection lost:** if the plugin cannot reach Flair, a message "Flair: connection lost, restart plugin" appears on this page and a count shows next to the plugin in the list. It clears by itself after the next successful check.

## Changelog

### 4.1.2 - 2027-01
- Much lighter on your eisy: Flair now sends a value only when it changed. Before, every value of every room and vent was re-sent on each check (about 370 updates every 90 seconds on a home with 17 vents); now a quiet home sends a handful. Nothing you see or use in programs changes.

### 4.1.0 and 4.1.1 - 2026-12
- Direct UD Mobile and Alexa alerts for vents going offline, low vent batteries and a lost connection to Flair (off until turned on; Alexa needs the Alexa Devices plugin).
- The Echo for Alexa alerts can be chosen by its name or its number.

### 4.0.0 - 2026-12
- Rebuilt for the new eisy, now maintained by macjeff.
- Each vent shows online or offline, battery volts and OK or Low, and the room's readings.
- Open, Close and Set Open commands for every vent.
- New summary node: vents offline, batteries low, vents monitored.
- Clear message on the plugin page if the connection to Flair is lost.
- Restart Plugin command.
- Not carried over from 3.0.1: Puck nodes, duct temperature and pressure, signal strength, setting room temperature, home mode, away mode and evenness.

FULLY COMPATIBLE WITH NEW EISY PLUGINS.
