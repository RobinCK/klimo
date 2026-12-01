# Klimo

Room-by-room heating and cooling for Home Assistant: rooms on top of your existing radiator valves,
thermometers and window contacts, any number of climate sources (heat pump, boiler, air conditioners,
electric heaters) chosen by season, weather and triggers, circuits and pumps with run-on, profiles and
schedules, a blackout power budget, native `climate` entities, Lovelace cards and notifications.

## Add-on options

| Option | Description |
|---|---|
| `log_level` | Backend log level (`trace`…`error`). Use `debug` while setting up or reporting a problem. |
| `database.driver` | `sqlite` (default, stored in `/data`, covered by HA backups), `mariadb` or `postgres`. |
| `database.host/port/name/username/password` | Connection details for an external database. For the official MariaDB add-on use host `core-mariadb`. The database name defaults to `klimo`. |
| `telegram_bot_token` | Optional. Token of Klimo's own bot from @BotFather; it keeps alerting while Home Assistant is down. Chats are paired in the UI (Notifications → Add a chat). |
| `mqtt_host/mqtt_port/mqtt_username/mqtt_password` | Optional. Only needed for a broker other than the Mosquitto add-on; with Mosquitto the credentials come from the Supervisor. Required for the Lovelace cards and the native entities. |

Changing options restarts the add-on. All climate configuration lives in the web UI and applies
instantly without restarts.

**MQTT status:** Settings → Integrations shows whether Klimo is connected to a broker, which one and how
many entities it published. Control does not depend on MQTT; the native entities and the cards do. MQTT
over TLS is not supported yet — use the broker's plain port (the Mosquitto add-on's default).

**Who may change what:** every Home Assistant user can open the panel and control rooms — targets,
boost, airing, the house profile. Configuration (rooms, sources, schedules, notifications, settings) is
limited to Home Assistant administrators while **Settings → Behaviour → Only Home Assistant
administrators change settings** is on (the default). The add-on answers only the Supervisor (ingress
and the watchdog) and its own container; other add-ons on the internal network are refused.

## Getting started

1. **System → Sources → Add a source** for every heat pump, boiler, air conditioner or electric heater.
   Pick the type, then how Klimo switches it and how it knows the source really runs, and **where it
   sends heat or cold** — a boiler or heat pump into the manifold and/or straight into circuits, an air
   conditioner or heater into its room; **Test for 2 min** checks the wiring. Bind its gas, electricity
   or heat meter under *Consumption meters* if it has one.
2. **Rooms → Add a room**: a name, a Home Assistant area and what heats or cools the room. Klimo offers
   the radiator valves, thermometers, humidity sensors and window contacts of the area by kind;
   **Add a device** finds anything else. The first room with radiators or a floor sets up the house
   circuit; the next ones join it. Then choose how the temperature is combined, the tolerance, the window
   reaction and how the valves are driven.
3. **System → Schema → Circuits & pumps** for hydronic systems: which sources feed which circuit, how
   it runs, the pumps and their run-on, the rooms on it. Where the boiler or heat pump and the circuits
   meet at a manifold or a hydraulic separator, add a **Manifold** above them, with its primary pump.
4. **Schedule**: the house schedule ships with weekday and weekend plans over the six seeded profiles
   (Home, Away, Eco, Night, Guests, Vacation); adjust the targets and the changes, or let **Quick setup**
   write the week from when you wake up, leave, come back and go to bed.

Profiles, triggers and actions are created with English names and notifications start in English,
whatever language Home Assistant speaks; rename anything, and pick the notification language in
**Settings → Units, languages and look**. An install that started on 0.1.0 gets the English name for
every seeded name nobody changed; its notification language stays as it was.

Every number in the panel has − and + (hold one to move faster) and can be typed: tap or click it,
Enter applies, Escape cancels, and the value is kept within its limits. It shows as many decimals as
its step, so every press changes what you see.

The panel has its own language, apart from notifications and cards: a browser's own choice comes
first, then **Panel language for everyone**, then the Home Assistant user's language, then the
browser's. A change applies at once — the panel reloads.

After every start Klimo watches for 20 seconds before it switches anything, and it compares every
device with what it expects before it sends a command.

## Concepts

- **Room** — a controlled space with its own targets, tolerance, sensors, windows and emitters. Its id
  never changes; its slug gives the entity id `climate.klimo_<slug>`. Switch **Klimo controls this room**
  off to only watch it. A room is under the schedule, under manual control or off.
- **Radiators** — with smart heads (Klimo sets each head) or with ordinary valves (hand valves or
  mechanical thermostatic heads; no device needed — the room then works as a room thermostat that
  switches the source and the radiator pump). A room may have both.
- **Emitter** — how a room receives heat or cold: radiators, underfloor heating, a fan coil or a towel
  rail on a circuit, or a room-level source (an air conditioner, a convector). Each emitter has a role per
  mode: *primary*; *top-up* (joins when the room lacks more than 1.5°); *trigger* (runs only while its
  source's conditions hold, and may store heat up to 1.5° above the target); *reserve* (only when every
  primary path fails).
- **Climate source** — whatever makes heat or cold: gas or electric boiler, heat pump, air conditioner,
  electric radiator, electric floor, infrared panel, or anything else. *Whole-house* sources feed circuits;
  *room* sources serve one room.
- **Circuit and pumps** — a hydronic branch of the house (radiators, floor, fan coils) fed by sources and
  joined by rooms. It runs as a whole with its source or by zones and rooms, with any number of pumps
  sharing one run-on, optionally on a manifold that passes its sources to every circuit on it, with
  supply/return sensors and its own primary pump.
- **Profile** — named targets for heating and cooling with per-room exceptions (own targets or off).
  Home, Away and Eco are system profiles (renamable, not deletable); Vacation is frost protection only.
- **Schedule** — a weekly plan of profile changes (15-minute steps) for the house, optional room schedules
  and dated exceptions.
- **Override** — a time-boxed manual change: a room target, boost, airing, room off, a room or house
  profile, a source locked off. Each one has an end ("until the next slot", 1 h, 3 h…, or none under
  manual control) and can be undone.
- **Meter** — a gas, electricity or heat counter of a source, or the energy counter of a pump's plug;
  Klimo reads its long-term statistics in Home Assistant for the consumption charts and costs.
- **Season** — heating, between seasons, cooling. **House mode** — Auto, heating only, cooling only or
  off (off still keeps frost protection, exercise runs and notifications).
- **Trigger** — a named live condition over Home Assistant; **action** — what changes while a trigger
  holds.
- **Incident** — one problem with a severity, facts and actions; the attention lists, the notifications
  and the cards are all views of incidents.
- **Journal** — every decision with its reason.

## Rooms

The tabs above a room page show each room's temperature, a dot for its state and, while the room asks
for heat, a flame (a snowflake when it asks for cooling). Under them the room has three parts, each its
own address: **Overview** (the temperature, the target, why, today's chart and the room at a glance —
a row per part of its settings with its state, each leading there), **Consumption**, and **Settings** —
a list of their parts (room and devices, sensors, what heats, tolerance, windows, valves, humidity,
targets by profile, smart functions, notifications, Home Assistant) with a live summary each, beside
the one that is open. Another room in the tabs opens on the same part. A phone shows the same parts as
screens of their own. **Order of the rooms** — the button after
**+** in the tabs, or beside it on the phone's *Rooms* — drags the rooms into the order the tabs, the
overview and the cards use. The phone's list still puts rooms that need attention first.

### Adding and editing a room

The add-room wizard has four steps: the name, the area and what heats or cools the room; the devices;
how to control it; a final check.

- **Devices**: one block per kind — smart heads, temperature and humidity, windows, air conditioner,
  heater, underfloor heating, dehumidifier — for what heats the room and for whatever the area holds.
  The area's devices are offered ticked. **Add a device** at the top (or **+ Add** in a block) asks
  what it is, then searches all of Home Assistant — the room's area first. A relay or `climate` entity
  that a source already switches cannot be added, a circulation pump is not offered as a heater unless
  searched for by name, and a device of another room is marked and moved here. A combined sensor is
  added once, through its temperature: its humidity comes with it.
- **What heats the room** follows the devices too: picking a smart head ticks the radiators. A room with
  ordinary valves needs only a thermometer and a source it may start; ticked smart heads without one
  offer to switch to ordinary valves. A thermostat on the radiator can measure the room by itself (it
  reads warmer than the room).
- **Circuits**: a room with radiators joins the house's radiator circuit, a floor room the floor
  circuit (and its zone valve, when the floor runs by zones). With none set up yet, the wizard sets it up
  once, for every room after.
- A problem the server finds is shown on the device it is about, and the wizard scrolls to it.

**Room and devices** on the room page (the **Edit room** button leads there) changes the room later: the
name and the area, what heats or cools it, and each device — **Replace** keeps its place and weight,
**Remove** takes it out (the last thermometer only after a warning that the room can then neither heat
nor protect itself from frost); removing the last head leaves the room with ordinary radiators. A removed head gets its own sensor, a 20° target
and an unlocked keypad back; a room that leaves the floor is taken off the floor pump and its zone valve
is released. Switching between smart heads and ordinary radiators hands every head back and keeps the
circuit. **Delete the room** hands the valves back the same way. Each change is journaled. Inside Home
Assistant a device's name or value opens Home Assistant's own dialog of that entity, with the history
of its state.

### Sensors and aggregation

- Any number of temperature sensors per room, each with a weight (0.1–2) and an include switch. The
  first one is the *main sensor*.
- **What counts as the current temperature**: median (the default for three or more sensors), average
  (the default for two), weighted, coldest, warmest or the main sensor. All six values are shown live, so
  the choice is easy.
- **Smoothing** (5 min by default) takes the noise out of cheap sensors; a 1° step reaches 63 % of its
  size after the smoothing time.
- **Outliers**: with three or more live sensors, one that differs from the others by more than 1.5° is
  not counted for a while (the majority is always kept) — a sensor next to a radiator or in the sun no
  longer moves the result.
- **Unavailable or silent**: a sensor that is unavailable, or has not reported for 1 h 30 min, is left
  out and you are notified. With no sensor left, the radiator valves' own readings are used, corrected by
  an offset Klimo learns while the room sensors work. With no data at all the valves fall back to 17°.
- A sensor excluded from a notification ("Exclude from the calculation") comes back by itself after
  10 minutes of good data.
- Humidity sensors are combined the same way (average, median, most humid, driest).
- The room page's **Today** chart is drawn from these sensors as the recorder kept them, combined the
  same way, so it shows the whole day also after Klimo was stopped or updated. New readings extend the
  line without a reload; the lowest and highest values of the day come from the exact readings. While
  the recorder cannot be read yet (right after a start) the chart says it is loading and asks again.
  On a phone the chart opens from the chart icon at the top of the room page, next to its settings.
- The arrows above the chart step back through the days the recorder still keeps (Home Assistant
  keeps 10 days by default): the temperature, the target band, when the room heated and the day's
  minimum, maximum and heating time; the profile strip above shows that day's plan. **Today** brings the current day back; past the oldest kept day the
  back arrow stops.

### Tolerance and requests

Each mode has a band around the target: heating starts at *target − below* and stops at *target +
above*; in between the room keeps what it was doing. Defaults: heating −0.2 / +0.2, cooling −0.3 /
+0.3. Target 20° with −0.2 / +0.2: heating starts at 19.8°, stops at 20.2°. A request lasts at least
5 minutes (*Shortest request*), so a source is never switched for a moment.

Per room you also decide whether the room may **start a source** (the heat pump or boiler starts for it
alone), **only join** (it heats only while the source already runs for other rooms — good for rarely
used rooms) or **never asks** (only its own devices work).

### Windows

- A window or door contact open for **60 s** triggers the room's reaction: **do not heat** (close the
  valves, the room does not ask), **switch to Eco**, **lower the target by 3°**, or **only notify**.
  After all contacts are closed for **2 min** the room resumes.
- Without a contact (or with every contact unavailable) a temperature drop of 1° within 5 minutes counts
  as an open window, for up to 30 min.
- A reminder comes after 20 min if the window is still open while the room is heated or cooled;
  "Ignore the window 30 min" suppresses the reaction, never the display.
- Klimo can switch off the valves' own open-window detection, so two mechanisms do not fight.

### Humidity, dew point and condensation

- Dew point and absolute humidity are calculated from the room temperature and humidity.
- **Warn above** 65 % for 15 min; **condensation risk** when the glass temperature comes within 3° of the
  dew point. The glass temperature is read from a glass sensor or estimated from the indoor and outdoor
  temperatures (the coefficient in Settings fits double glazing by default).
- **Airing**: suggest airing in a notification, or pause the heat in the room for 10 minutes by itself.
- **Dehumidifier**: a switch that turns on above 62 % (for 2 min) and off below 57 % after at least
  10 min; off while a window is open or the room is aired.

### Radiator valves

Valves are found through Zigbee2MQTT (and any `climate` entity), with their capabilities: an external
temperature input, a calibration offset, valve opening limits, child lock, open-window detection. The
control method is chosen per room:

| Method | How it works |
|---|---|
| **Room temperature → into the valve** (recommended) | The valve gets the room temperature as its external sensor; while the room asks for heat its setpoint is the top of its range, once warm a little below the target. |
| **Dynamic offset** | The valve's calibration offset is adjusted so it "sees" the room temperature. For valves without an external input. |
| **On / off** | Setpoint 30° when the room heats, 5° when it does not. Works with any valve; the swings are larger. |
| **Valve opening, %** | Klimo regulates the opening itself (PI control). The most precise; more commands drain the battery faster. |

- **While the room asks for heat the valve is opened fully** (the top of its range, as turning it to the
  maximum by hand), and once the room is warm its setpoint drops below the target and it closes: two
  writes a cycle. A valve regulates on its own sensor by the radiator and its own curve, which throttles
  degrees short of a setpoint near the target — so the room stopped short while the boiler ran on.
- **A room that does not warm**: asking for heat, a source running for it, and no warmer than its best
  for 45 min — the room shows *Not warming* (since when and at what temperature) and Klimo sends its
  valves their setpoint again every 15 min, in case one dropped it. Check the valve and the radiator.
- With the room temperature sent into the valve, Klimo also switches the valve to its external sensor
  (on an Aqara E1 the switch is called simply *sensor*). Without that switch the valve keeps
  regulating on its own sensor beside the hot radiator and closes before the room is warm.
- Every command is confirmed against what the valve reports: no answer in 2 min → retry, up to 3 times,
  then a warning, then a quiet retry every 15 min. The room temperature sent into a valve that never
  reports it back (on an Aqara E1 Zigbee2MQTT leaves that input «unknown») counts as delivered once Home
  Assistant takes it.
- **Save the battery**: the room temperature is sent at most every 5 min and only on a change of 0.2° or
  more (at once for 1°), with a keep-alive every 30 min.
- **If a valve is turned by hand**: keep it until the next schedule slot, revert it after a minute, or
  save it into the profile. With the child lock on, only changes from the HA UI count: a setpoint a locked
  head shows by itself (after a restart, a rejoin or a reset) is put back at once, with a line in the
  journal. The number turned
  becomes the room's target. A valve that reports every step while it turns is read once the knob has
  rested for 5 s, so the last step counts; Klimo writes nothing to it meanwhile and for 30 s after.
- **Resend the targets after Zigbee2MQTT restarts** — Klimo notices the bridge coming back and re-sends
  every target and setting.
- When a room or a valve is removed, the valve gets its own sensor back, a target of 20° and its child
  lock released. When the add-on stops, valves are handed back to their internal sensor with the current
  target.

### Air conditioners and room heaters

- An air conditioner can be the room's primary cooling, a top-up for heating (when the room lacks more
  than 1.5°, not below −5° outdoors) and a dehumidifier. **How to control the air conditioner**: *Room
  target* (Klimo corrects the AC's setpoint by the difference between its own sensor and the room, at most
  1° every 5 min), *On/off* (fixed setpoints, Klimo's band decides) or *As is* (the room target, the AC
  regulates itself).
- **Quiet fan at night** (23:00–07:00) and **Dry the air above 60 %** instead of cooling when the
  temperature is already fine.
- An electric heater stops at once when the room overheats or reaches its hard limit (26° by default),
  regardless of its minimum run.

### Smart functions

| Function | What it does |
|---|---|
| Optimal start | Learns how fast the room warms up and starts early, so the target is reached at the start of the slot, not after it. |
| Overheating protection | Above 26° the valves close even with a manual target. |
| Frost protection | Even when the room is off, keep at least 7° (always on). |
| Valve exercise in summer | Every Sunday at 10:00 the valves open and close, so they do not seize. |
| Weather compensation | In frost the room starts heating a little earlier (the threshold rises by 0.1° for every 5° of frost). |
| Sun in the windows | Rooms on the sunny side start cooling earlier, by the forecast. |

## Targets, profiles and schedules

The Schedule page has three tabs, each with its own address and the same on a phone: **Schedule** (the
week), **Profiles** (the list and the open profile) and **Priority** (who wins when rules disagree). A
profile shows its name, its heating and cooling targets and when it switches on by itself; what each
room does in it and its colour and icon fold away until opened, and **Duplicate** / **Delete** close it.

- **Effective target** = the active profile's value for the room, after every layer and modifier, with
  where it comes from and until when. The room page shows it as "Target 20.0° · Home until 23:00".
- **Who wins when rules disagree** (Schedule page): frost protection › open window (both locked) ›
  manual change › calendar › presence › room schedule › house schedule; the last four can be reordered.
- **Manual changes** last until the end of the slot, a chosen time, until you resume the schedule
  (manual control, see below), or forever (which writes the value into the active profile). Boost (+1°
  for 30 min) and airing (10 min) are one tap. Every change can be undone for 30 seconds.
- **A target set in Home Assistant** (a thermostat card, HomeKit, voice) lasts until the next slot by
  default (Settings → Behaviour); in a room under manual control it stays manual with the new value.
- **Presence**: *everyone left* (all persons away for 15 min → Away), *someone is coming* (within 3 km),
  *someone is home* (cancels Away in the middle of a schedule slot). Choose the people in Settings first.
- **Calendar**: an event matching a text on a calendar entity switches to a profile, with pre-heating
  (Guests 60 min before "Guests" on the family calendar).
- **Vacation**: until a date, returning to normal 3 hours early so the house is warm on arrival.
- **Exceptions** in the schedule cover holidays and days off.
- **Day types**: the days with the same plan form one type («Weekdays», «Mon–Thu», «Friday», «Weekends»),
  and an edit of a type changes all its days. Under the type, switch a day off to make it a type of its own
  (the view stays on the type), or switch a day on to give it this plan and put it in the type — Saturday
  and Sunday taken out and then joined become «Weekends». **New day type** picks the days of a type at
  once. Types made by hand are remembered in the browser, per schedule, even when their plans are equal.
- **Changes**: a day is a list of changes — «17:30 → Home» holds until the next one, and the last one
  holds over midnight («23:00 → Night» until 06:30). A change opens in place (a sheet on a phone): its
  time in 15-minute steps (−/+, or typed), its profile with the target it gives, and **Delete the
  change**; **Add a change** splits the longest stretch of the day. A change's handle drags it up or down
  the list (or the arrow keys on it move it a place): its shadow stays in place, a line shows where it
  will go, and the stretches swap places, each keeping its length, the first one keeping its start time.
  Dragging leaves the details closed (an open change stays open). Changing a profile, deleting and
  reordering can be undone for 8 seconds.
- **The day chart** draws the heating or the cooling target (the switch above it) over the profile
  stretches, and is edited in place: drag the line between two stretches (or the time above it) to move
  that change, grab a stretch in the middle to move it whole, or pick a profile under **Draw a stretch**
  and drag over the chart to paint it there (tap the profile again to stop). A focused time moves with the
  arrow keys (Shift: one hour); a click on a stretch opens its change. On a phone the chart takes the
  full width with its scale inside and no times above it (they are in the list of changes); a finger on
  it scrolls the page, and with a profile picked a finger paints. Under a room schedule the whole house's
  plan on the same days is shown to compare.
- **Now**: the line on top tells what the schedule gives now (today's exception included), until when and
  what comes next; **Quick setup** sits beside it.
- **Quick setup** writes the whole week from four times — waking up, leaving, coming back, going to bed —
  for the weekdays and the weekend, or with someone at home all day; it can be undone for 8 seconds.

## Manual control

Every room is in one of three modes, chosen next to its target on the room page, on the thermostat
card or from Home Assistant:

| Mode | What it means |
|---|---|
| **By schedule** | The room follows its profiles and schedules. A change for 1 hour or until the next slot is temporary: the room page shows its end, and the room goes back by itself. |
| **Manual** | The room holds its own target with no end. The schedule, a house profile change and presence do not touch it. −/+ change the value without asking how long. |
| **Off** | The room is off with no end. Frost protection stays: below the frost limit (7° by default) it is heated anyway. |

An open window still pauses a room under manual control, and frost protection acts in every mode.
Rule offsets and blackout limits apply as to any manual change. A temporary change made in a manual or
switched-off room returns to that mode when it ends.

**Resume schedule** in a room ends its manual, temporary, boost and off changes. The house has two
modes on the house profile tile: **Schedule**, and **Manual** — the house schedule is paused and the
current house profile holds. **Resume schedule for the whole house** resumes the house schedule and
every room's manual or temporary change; rooms switched off stay off until they are resumed one by
one. Manual control survives a restart of the add-on. The journal records who changed a mode and
through which entity.

### From Home Assistant

An add-on cannot add services to Home Assistant; these entities and one event do the job:

| Entity | What it does |
|---|---|
| `climate.klimo_<room>` | `auto` resumes the schedule, `heat` / `cool` / `heat_cool` switch the room to manual control at its current target, `off` switches it off. A temperature set while the room is manual keeps it manual; otherwise it lasts as Settings → Behaviour says. |
| `select.klimo_<room>_control` | `Schedule`, `Manual` or `Off`. Attributes: `mode` (also `temporary`), `since`, `until`, `set_by`. A temporary change reads `Schedule`. |
| `switch.klimo_schedule` | On = the house follows the schedule, off = the house schedule is paused. Turning it on resumes the whole house. |
| `button.klimo_<room>_resume_schedule` | Resumes the room. |
| `button.klimo_resume_schedule` | Resumes the whole house; rooms switched off stay off. |

```yaml
# a room under manual control at 21°
action: climate.set_temperature
target:
  entity_id: climate.klimo_vitalnia
data:
  hvac_mode: heat
  temperature: 21

# back to the schedule
action: button.press
target:
  entity_id: button.klimo_vitalnia_resume_schedule

# the room's mode through its select
action: select.select_option
target:
  entity_id: select.klimo_vitalnia_control
data:
  option: Manual

# pause the house schedule (turn_on resumes the whole house)
action: switch.turn_off
target:
  entity_id: switch.klimo_schedule
```

Scripts and automations can also fire the event `klimo_command`:

```yaml
- event: klimo_command
  event_data:
    command: set_target      # resume_schedule | set_schedule | set_manual | set_off | set_target
    room: Living room        # room id, slug, name or one of its Klimo entities
    target: 21.5
    duration: 2h             # slot | 1h | 2h | 3h | morning | until | manual | forever
```

Without `room`, `resume_schedule`, `set_schedule` and `set_manual` act on the whole house. `set_manual`
with a `target` holds that value. `set_target` without a `duration` lasts as Settings → Behaviour says,
or stays manual in a room under manual control; `duration: until` takes `until` as a time (ISO or epoch
milliseconds). A command that cannot be applied — an unknown command or room, a missing target — is
written to the journal with the reason. Settings → Integrations has these examples with your rooms'
entity ids, ready to copy.

## Climate sources

### How Klimo controls a source

| Control | Switching | Notes |
|---|---|---|
| **Relay (dry contact)** | `switch` on/off, optional stages (electric boilers) and an inverted contact | Closed — heats, open — does not. The relay's own countdown is not used. |
| **Climate entity** | `hvac_mode` per Klimo mode, setpoint from the weather curve, the room target or a fixed value | Heat pumps, boilers with OpenTherm/eBUS bridges, air conditioners. |
| **Flow temperature** | an enable switch plus a flow setpoint `number` and an optional mode select | |
| **Scripts** | `script.turn_on` with `{mode, setpoint}` once per start and stop | |
| **Anything from HA** | your own service calls for on, off and setpoint changes | |

**Proof it runs** — each source confirms its start: the entity is on, power above a threshold, the
`hvac_action` reports heating/cooling, the relay reads back, or a state in a list. Defrosting counts as
running and pauses the timers.

**Where it delivers** — a whole-house source (boiler, heat pump) feeds a manifold, and through it every
circuit on it, and/or circuits directly; rooms on those circuits can then start it. A source connected
to nothing never runs for the rooms. A room source (air conditioner, heater) serves one room: the room
uses it through its own link, created with the source, so it heats or cools as soon as it is added —
also one added from **Add a source**. **Change** next to **Where it delivers** on the source's page
edits the choice.

### Guards and failover

| Type | Min run | Min pause | Starts / h | Confirm within | Unavailable after |
|---|---|---|---|---|---|
| Gas boiler | 5 min | 5 min | 6 | 3 min | 1 min |
| Electric boiler | 3 min | 3 min | 10 | 2 min | 1 min |
| Heat pump | 10 min | 5 min | — | 5 min | 3 min |
| Air conditioner | 5 min | 3 min | — | 2 min | 10 min |
| Electric radiator, IR panel | 2 min | 2 min | — | 1 min | 1 min |
| Electric floor | 5 min | 5 min | — | 2 min | 1 min |

- A stop asked by a person, a schedule or a rule honours the minimum run; safety stops (fault, overheat,
  dew guard, blackout emergency) do not.
- No confirmation, an error code, or unavailable for longer than the limit → **fault**: the source is
  switched off, the next eligible source starts **on the same tick**, and you get a critical
  notification. The source is retried after 15 min and takes the lead back when it confirms.
- A source commanded off that still draws power after 2 min is reported and switched off again every
  minute.
- **Test for 2 min** runs the source (minimum pause and safety still apply) and reports whether and
  when it confirmed; it never raises an incident.
- **Off for a while…** locks a source out until a time (frost protection may still use it as a last
  resort). **When it may run** adds per-source conditions (outdoor limits, triggers, tariffs).
- **Linked sources**: duplicate a source as *linked* and it follows its template for guards, energy,
  limits, conditions and curves, keeping only the fields you change.
- **Weather curve** of the flow temperature: points of outdoor → flow temperature, a shift, minimum and
  maximum; the setpoint is written when it changes by 0.5° or more, at most every 10 min.
- When the add-on stops, a relay without a watchdog is switched off; a relay with a watchdog and
  climate or flow sources are left as they are, and the watchdog or the device's own regulation takes
  over.

### Consumption and cost

A source can have **meters** — one for gas, one for electricity and one for heat — chosen on the source
page under *Consumption meters*:

- **Gas**: a counter in m³, ft³, L, kWh or MJ (device class `gas`, state class `total_increasing` or
  `total`). A boiler and a stove on one meter: the hours, days and months show everything the meter
  counted; a single run gets only the gas used while the boiler ran.
- **Electricity**: what the source itself draws — an energy counter in kWh, or a power sensor in W or
  kW, which is added up over time (an estimate). For a gas boiler that is the energy sensor of its own
  smart plug (its pump and electronics). A source saved before meters existed uses its power sensor.
- **Heat**: a heat meter in kWh. With it the page shows the boiler's efficiency (heat ÷ the energy of
  the gas) or the heat pump's COP (heat ÷ electricity).

Klimo stores no readings. The **Consumption** block of a source reads the meters' long-term statistics
in Home Assistant — by the hour for a day, by the day for a week or a month, by the month for a year —
so a meter bound today shows its whole recorded past. Under the bars are the outdoor temperature and
the running time, each on its own scale; hover, tap or use the arrow keys for all values of one column,
or switch to the table. The tiles show the total, the change against the period before (up to the same
point while the period runs), the cost, the gas per degree-day and the running time. A degree-day is
one degree below 18° outdoors for a whole day; dividing by it takes the weather out, so a lower number
means the house or the boiler got more efficient, not that the month was warmer.

For a day or a week, **Runs** lists every start with what it used. A single run needs the meter's state
history, which the recorder keeps for `purge_keep_days` (10 days by default): older runs show only
their time. Values marked ≈ are estimates — the meter reported rarely, or one reading covered several
runs and was shared out by running time. A meter that is reset or replaced is skipped, not counted.
Without a state class Home Assistant keeps no statistics and the chart stays empty: set
`state_class: total_increasing` in the integration or with `homeassistant: customize:`.

A **pump** has a meter too: the energy sensor of the plug or relay it is switched by (kWh, or a power
sensor in W). Choose it under *System → Consumption → Pump meters*, on the pump's card in its circuit
or, for a collector's pump, in the collector's settings under its pump; the energy sensor on the
pump's own plug is offered first.

**System → Consumption** shows the whole house and who used it, for a day, a week, a month or a year:
the gas, the electricity and the cost against the period before, a chart of gas or electricity, and a
row for every source and pump — its gas, electricity, cost and running time. A meter shared by two
sources counts in both rows and once in the house. A row without a meter says so; a source's row opens
its page, where its meters are chosen.

**By room** shares the sources' and the pumps' gas and electricity out between the rooms. Each hour a source
or a pump ran (each day in a year), what its meter counted goes to the rooms that took its heat or cooling meanwhile, by how
long each took it: a room takes it while it asks, and a floor that runs with the source while its pump
runs (with no pump of its own, its collector's; with none, while the source runs). Two rooms asking the
whole hour get half each; one asking the whole hour and one for half of it, two thirds and one third.
What ran while no room took it (run-on, frost protection, a stove on the same gas meter, standby) stays
under *No room took it*. A pump's meter (the energy sensor of its plug) goes to the rooms of its loop — a
collector's pump, to the rooms of the collector's loops — the same way: a floor's pump to the floor's rooms
while it runs, on top of their share of the boiler; a radiator pump to the rooms that asked while it ran.
Its standby and weekly exercise go under *No room took it*. A room's asking
is kept 400 days; before version 0.2.15 it was kept 30 days, so older periods go under *No room took it*.
A meter only a room's own sources have (an air conditioner or a heater on its own plug) is that room's
whole, standby included. In a year each day is shared as a whole, so a month there can differ a little
from the same month viewed on its own.

**A room's own consumption** is on its page, under the hero (on a phone: the *Consumption* row of the room,
or a row of *By room*): its gas, electricity and cost for a day, a week, a month or a year against the
period before, the time it was heated or cooled, its part of what all the sources and pumps used, a chart per
hour, day or month with the outdoor temperature and the heated time under the bars, and **Where it came from**
— each meter of the sources and the pumps that serve it, the room's part of it and how long the room took
heat while that source or pump ran. A source serving the room without a meter is named, its use not counted. The change
against the period before is left out while that period is recorded only in part: Klimo's records of
when rooms asked begin at its install and are kept 400 days.

**Prices** are set in *Settings → Energy prices*: the currency, the price of a kWh of electricity, the
price of gas per m³ or per kWh, the calorific value of the gas (10.5 kWh per m³ unless the bill says
otherwise) and the boiler's efficiency (90 % unless set; a condensing boiler gives 95–98 %). The **Energy** tile of the overview adds today's gas, electricity and cost of all sources
and pumps with meters.

**The heat characteristic** under *By room* shows what the house itself is like. Day by day over the last
30 complete days it puts the heat the sources gave the rooms against the difference between the rooms
(the mean of Klimo's `sensor.klimo_<room>_temperature`) and the outdoors, and draws a line through them.

- **Heat** is gas × calorific value × the boiler's efficiency, plus the heat meters of sources that burn no
  gas (a heat pump's), counted only in the hours those sources heated by Klimo's records of their runs.
  Hot water, a stove on the same gas meter and the boiler's standby between the runs are not the rooms'
  heat and stay out; a day the boiler did not heat (or before Klimo kept its runs) has none.
- **The line** goes through the days with heat and at least 2 K of difference. Days less than 3 K above
  the difference where the line reaches zero heat ran the heating only part of the time (the season
  starting, a mild day); they are left out and the line drawn again. It shows from 5 days spread over 3 K.
- **When the days scatter too much for a line** (it explains less than 60 % of them), the house stores heat
  one day and gives it back the next — a heavy house, the season starting, a room heated up by hand. Then the
  heat loss is the heat of the longest stretch up to yesterday that starts and ends within 0.3 K of the same
  indoor temperature (at least 7 days), ÷ its degree-days: what the walls stored and gave back cancels out.
  The house's own gains are counted in there, so in a frost it needs a little more, and there is no balance
  temperature to show. The chart draws that figure as a line through zero.
- **Heat loss** is the slope in W/K (to 5 W/K). **Needed at −10 °C / −20 °C** is that loss × the difference
  from the rooms' mean: what the heating must give on a cold night, the gains not counted on, as a heat
  load is calculated. **No heating needed above** is where the line reaches zero heat — the house's gains
  (people, appliances, the sun) cover the rest; it is not shown when the line does not reach zero below
  the rooms' temperature.

Electric heaters and air conditioners without a heat meter are not counted, so a house they help heat
reads as losing less than it does.

## Strategy

### Heating

- **Heat chain**: the order in which sources are tried (drag to reorder). Each source has a role —
  main, reserve, top-up — shown on the schema.
- **How the heat pump and the boiler work together** (bivalence):
  - *Alternately*: above the bivalence point (−10° by default) only the heat pump, below only the
    boiler; back to the heat pump when it warms up by the return hysteresis (2°).
  - *In parallel*: below the point both run.
  - *Partly in parallel*: both between the point and the heat pump limit (−15°), only the boiler below.
  - The outdoor temperature is a 10-minute average, so a gust does not flip sources.
- **The boiler helps a heat pump that is not keeping up**: rooms short of their target by 1° for 45 min
  bring in the next source (not in the first 30 min after the heat pump starts, nor while it defrosts).
- **Heating not needed** above 15° outdoors (10-minute average): central heating stays off.
- **Extras in the rooms**: room-level top-ups (air conditioners, convectors) can be allowed or not per
  source.

### Cooling

- **Cool chain**: air conditioners and a heat pump that can cool, in your order.
- **The heat pump mode is chosen** *by the rooms' requests* (switches to cooling when most floor rooms
  ask for it) or *by the weather*; it changes mode at most once every 3 hours.
- **Dew point guard for floors and fan coils**: the supply water is kept at the dew point of the most
  humid served room plus a margin (2°). If the water still gets too cold, the floor stops at once (hard
  guard), its pumps run on for 2 min, and the floor rests for **30 min**. Three trips within 2 hours lock
  floor cooling **until midnight**; the incident stays open meanwhile and the lock ends by itself.
- **No floor cooling in humid rooms**: a room above 65 % humidity is left out of the floor loop.
  A room whose every humidity reading is unavailable for 5 minutes is left out too, until the readings
  have been back for 5 minutes ("Humidity unknown — no floor cooling").
- **Drying instead of cooling**: an air conditioner switches to drying above 60 % when the temperature
  is already fine.
- **Sun in the windows**: sunny rooms start cooling 30 min earlier, by the forecast.
- **Start the heat pump for a single room** (off by default): a room that has its own air conditioner
  is cooled by it, not by the central heat pump.

## Season

- The outdoor temperature comes from **Settings → House → Outdoor temperature sensors**: one
  thermometer or several, combined like a room's — median, average, the coldest, the warmest or the
  first in the list. The coldest suits a sensor the afternoon sun can reach. A sensor that is
  unavailable or silent for 30 min is left out; with none left, the last value is held for 30 min,
  then the weather entity's temperature is used. The 10-minute and 3-day averages are taken over the
  combined value, hour by hour.
- In **Auto** the season follows the 3-day average outdoor temperature: heating below 15°, cooling
  above 22°, between seasons in the middle; 1° hysteresis to leave a season, the change has to hold for
  6 hours and a season stays at least a day.
- **When heating is allowed** / **when cooling is allowed**: month limits (heating September–May,
  cooling May–September by default).
- **Between seasons**: central heating still starts for a room colder than its target by 1°; each room
  can use whatever it has (an AC may cool one room and heat another).
- The house mode (Auto, heating only, cooling only, off) is in the header, on the System page, and in
  Home Assistant as `select.klimo_season_mode`.

## Circuits and pumps

Circuits belong to the house: set one up once (System → Schema → Circuits & pumps, or from the add-room
wizard) and rooms join it. Each card shows what feeds the circuit, how it runs, its pump and run-on, and
the rooms on it.

- **How a floor runs**: *the whole floor — together with the source* (the default; the usual "floor pump
  with the boiler": the pump runs whenever a source of the circuit runs, rooms only ask for heat by their
  temperature), or *by zones — a valve in each room* (a cold room opens its zone valve, the pump runs
  while any zone is open, the last zone closing starts the run-on).
- **When the radiator pump runs**: *by the rooms* (the default: while smart heads are open or a room with
  ordinary radiators is colder than its target) or *together with the source*. A room with ordinary
  valves works as a room thermostat in either mode: it starts the source and this pump.
- **Rooms on the circuit**: add a room, take one off (its heads get their own setpoints back, its zone
  valve is left open on a heating-only floor and closed on one that also cools), or give a room a zone
  valve on a zoned floor.
- **Merge into…**: a house set up with a circuit per room merges them into one; rooms and pumps move,
  the empty circuit goes.
- A zoned floor without a **bypass** never has its pump push against closed zones: while a source must
  keep running, all zones open.
- **Run-on after a stop** takes the remaining heat out of the loop: 3 min for radiators and 10 min for a
  floor by default, separately for heating and cooling. A new request during the run-on restarts it, it
  never stacks.
- A pump is also forced on for frost protection, while its source is held on by its minimum run, before
  a source that needs flow starts (a 20 s pre-run of the pump of the circuit that asks — a floor zone does
  not start the radiator pump), during a source test, and for 2 min after a dew-guard stop.
- A heating-only circuit never gets chilled water: while a source cools, its pumps stay off and its zone
  valves closed.
- **Several pumps per circuit**: all together, or duty and standby — the standby pump takes over when
  the duty pump is unavailable for a minute, and the roles rotate at the weekly exercise.
- **Manifold** (System page, **+ Manifold**, or the dashed **Add a manifold** box on the schema): where
  the sources meet the circuits — a distribution manifold or a hydraulic separator. Every source on it
  feeds each of its circuits: a boiler added to the manifold heats all of them, a circuit put on it gains
  its sources, and one taken off keeps them and is fed directly. Its **primary pump** runs while a source
  of the manifold runs or a pump of its circuits does, for its own run-on after the stop (or the longest
  circuit run-on, when that is longer), and before a boiler starts, so water moves through it. Supply and
  return sensors are optional. Deleting a manifold leaves its circuits with their sources and switches
  its pump off. A simple house — one boiler straight into one loop — needs none.
- **Mixing valve**: a `number` with the floor supply temperature (35° heating, the dew-safe value when
  cooling).
- **Pump anti-seize run**: every Sunday at 10:00 a pump that has been off for a day runs for a minute.

## Triggers and actions

A **trigger** is a live condition built from blocks: an entity state, a number above or below a value
(with an exit hysteresis and a delay), a template, a time window or tariff, the sun, the weather, or other
triggers, joined by all/any/not. Each trigger decides what an unknown input means. The seeded ones:

| Trigger | Default condition |
|---|---|
| Blackout | `binary_sensor.<grid>` reports the grid offline |
| Sun during blackout | Blackout, PV power − house load above 1500 W for 5 min (exit at 1000 W) and battery ≥ 95 % (exit at 90 %) |
| Night tariff | 23:00–07:00 (or your tariff entity) |
| Frost | outdoor 10-minute average below the bivalence point (exit 2° higher) |
| Battery low | Blackout and battery below 40 % (exit at 45 %) |

An **action** applies while its trigger holds: allow only some sources, forbid others, shift the targets
(+1.5° in rooms that can store heat when the sun is free), cap the power, pre-heat to the next schedule
slot, make a source depend on the trigger, or run pumps only on demand. The seeded actions: *Save energy*
(battery low: gas boiler only, electric sources off, targets −1°), *Store heat* (sun during blackout) and
*Electric pre-heat* (night tariff). Actions on the System → Strategy & triggers page show when they last
fired.

## Energy during a blackout

While the *Blackout* trigger holds:

- Electric sources share a **budget** (4.0 kW by default, or the inverter's limit minus the house load);
  starts are staggered by 30 s and admitted only if they fit.
- Above the budget for 30 s, the first source in **What to switch off first** is shed (at most one per
  stagger); far above it (125 %) minimum run is ignored.
- Gas boiler and pumps are exempt while the battery is above 20 %. At **20 %** (critical) everything stops
  except frost protection.
- **Where Klimo learns about energy**: the grid, PV power, house load and battery entities.
  `sensor.klimo_power_used` shows what Klimo's sources draw.

## Notifications

### Channels

| Channel | Sending | Actions back |
|---|---|---|
| Home Assistant app | `notify.mobile_app_*`; critical alerts use iOS critical alerts and the Android alarm stream, so they sound through silent mode and Do Not Disturb | Buttons: Got it, Ignore 30 min / until morning, Exclude from the calculation, Retry now, Ignore the window, Air 10 min, Back to schedule, Open Klimo |
| Other notify services | any `notify.*` service | — |
| Telegram through HA | `telegram_bot.send_message` with inline buttons | `telegram_callback` events from known chats |
| Klimo's own Telegram bot | Bot API with `telegram_bot_token`; works while Home Assistant is down | inline buttons; chats are paired with a one-time `/start <code>` (valid 10 min) |
| HA sidebar | `persistent_notification`, dismissed when the problem is over | — |
| Automation event | the `klimo_event` event and the MQTT topic `klimo/events` on every change | — |

Klimo's own bot and Home Assistant's `telegram_bot` integration must not poll with the same token: if
another poller is found, Klimo stops polling and reports it (sending still works). Button presses are
accepted only from paired chats, known phones and the UI; a button older than 24 h answers that it
expired.

### Delivery

- **What goes where**: a matrix of events × targets. Exactly one target is primary; critical events are
  locked on for it. One target can be the escalation target (a family group).
- **Severity**: critical (a source failed or unavailable, frost risk, Zigbee2MQTT offline, Home Assistant
  disconnected, battery critically low) bypasses quiet hours, repeats every 30 min (up to 6 times) until
  someone presses **Got it**, and escalates after 10 min. Warnings and events wait for quiet hours and are
  grouped (similar messages within 2 min become one).
- **Quiet hours** 23:00–07:00 with a morning digest of what is still open.
- **Every message names the device** and where it is — the room, or *Outdoors* — with the name from the
  Devices page ("Bedroom · Dresser: offline 20 min"). Two devices with the same name in one place, or a
  name that only says what the device is ("Temperature"), get their entity id; a grouped message and the
  digest give each device its own line.
- **When it is over**, a short silent message goes to the same targets; the phone notification is
  replaced, the sidebar one dismissed.
- **Daily summary** at 21:00 and a **weekly report** on Sunday: runtime and cycles per source, energy,
  room minimum and maximum, problems.
- **Personal settings**: each household member picks which of their own targets get which levels, and
  their own quiet hours.
- **Test notification** ignores quiet hours and grouping and reports the result per target.
- If every channel fails for a critical message, Klimo falls back to a persistent notification and
  retries; a channel that fails three times in a row is reported.

### Entity watch

Every entity Klimo uses is watched automatically — a source's command entity unavailable for its limit,
a relay for 1 min, a Zigbee2MQTT bridge offline for 1 min, each outdoor sensor silent for 30 min, room
sensors for 1 h 30 min, window contacts unavailable for 2 h, pumps and valves for 10 min. Add any other
entity with its own rule (unavailable, silent, offline, not confirmed, or a custom condition).

## Devices and health

The Devices page lists every device Klimo uses — per Home Assistant device, with its room, model,
transport (Zigbee2MQTT, Wi-Fi, ESPHome…), state, battery with an estimate of how long it lasts, Zigbee
signal (6-hour median LQI), last report and the entities. **Notify me when**: battery below 20 %, no
connection for longer than 1 h 30 min (mains devices 10 min, integrations 3 min), a valve did not confirm
after 3 attempts, signal steadily below LQI 60. Zigbee2MQTT instances (several are supported) can resend
all targets, and do so automatically after a restart.

**Zigbee2MQTT instances are found by themselves**: every bridge announcing itself on the broker
(`<base topic>/bridge/state`) is added as an instance. One you remove is remembered and not added again,
however often its bridge announces itself (after every restart of Klimo or of the bridge) — say, a
second Zigbee2MQTT for the garden that has nothing Klimo uses. To bring it back, add an instance by hand
with its base topic.

**Last seen and signal.** The last report is the freshest sign of life of the device: the newest report
of any of its entities in Home Assistant, or Zigbee2MQTT's own last seen. A sensor that repeats the same
value changes no state that Home Assistant passes on, so with MQTT available Klimo also listens to the
Zigbee2MQTT topics: each device message brings its link quality, battery and last seen, and
`bridge/devices` names the devices. Zigbee2MQTT adds its link-quality and last-seen entities to Home
Assistant disabled, so this is usually where the signal comes from. Turn on **last seen** in Zigbee2MQTT
(Settings → Advanced, `advanced.last_seen: ISO_8601`) for exact times, including messages kept by the
broker while Klimo restarts. Without MQTT, or when Zigbee2MQTT does not send the link quality, the signal
shows a quiet «—»: unknown, not weak — red is only for a known weak link. A device that is back shows as
back within seconds and its incident closes at once; going offline still waits for the limits above.

## Day by the hour

The overview's **Day by the hour** puts the day on one 24-hour axis: the profile, every source, the pumps
with their run-on, one row for when any room asked for heat (or cooling) and, under it, a row for each
room that asked — with how long, leading to the room; the rooms that never asked are named below. Point
at the bars (or touch them) for a line through every row at that moment and the list of what ran then;
the arrows step through the days before. The row of all the rooms opens and closes the rooms under it. On
a phone the **Today** row of the overview opens it as a page of its own, each label above its bar, with
the moment picked kept in sight above the rows.

## Decision journal

Every decision is journaled with its reason: sources started, stopped, failed over and recovered, pumps
and their run-on, valves confirmed or retried, windows, profile changes, triggers, manual changes (with
who made them), restarts. Filter by sources, rooms, devices or system. Kept for 30 days; run periods of
sources, pumps and profiles (the **Today** strips and runtime statistics) and when rooms asked for heat
(the **By room** split of consumption) for up to 400 days.

## Lovelace cards

Nine cards — `custom:klimo-room-card`, `custom:klimo-rooms-card`, `custom:klimo-thermostat-card`,
`custom:klimo-house-card`, `custom:klimo-system-card` and the widgets `custom:klimo-heating-card`,
`custom:klimo-heat-loss-card`, `custom:klimo-cycles-card` and `custom:klimo-inertia-card` — with visual editors. With MQTT available the
add-on copies `klimo-cards.js` into the `www` folder of the Home Assistant configuration and registers
`/local/klimo-cards.js` as a dashboard resource (module); Settings → Integrations → Dashboard cards shows
the status and a YAML snippet for any room. YAML-mode dashboards need the resource added by hand:

```yaml
lovelace:
  resources:
    - url: /local/klimo-cards.js
      type: module
```

The cards read `sensor.klimo_hub`, `sensor.klimo_<room>_card`, `sensor.klimo_reply` and `sensor.klimo_stats`, find them by
their attributes (renamed ids keep working) and send commands through `mqtt.publish` on `klimo/command`.
Texts arrive in the notification language; the card chrome follows `language` (`auto` = Home Assistant).
A target change waits 3 s for more taps, then offers an undo for 8 s. The thermostat card switches the
room between Schedule, Manual and Off; under manual control a new target asks no duration, and the
house card's **Resume schedule for the whole house** works as on the house profile tile.

A room card says quietly, right of the temperature, how fresh it is — when the room's temperature
sensors last reported («3 хв тому»), in the warning colour after an hour of silence. A tap opens the
room's details: under **Room** Klimo's own values (temperature, humidity, dew point, target, window,
demand), under **Sensors** every sensor of the room with its reading, when it last reported and whether
Klimo counts it (not counted, off from the others, silent for a while, unavailable). Any of these rows
opens Home Assistant's own dialog of that entity, with its history chart.

The house card's **Source** and **Pumps** tiles open the day by the hour, read from Home Assistant's
history of Klimo's own entities (`binary_sensor.klimo_source_*`, `binary_sensor.klimo_pump_*` and every
room's heat and cool demand): when each source and pump ran, when any room asked and each room that did,
with how long. A finger (or the pointer) on the bars tells what ran at that moment; the arrows step
through the days the recorder keeps, and **Open in Klimo** leads to the same day in the panel.

The widgets chart the house rather than control it:

- **Rooms and heating** (`klimo-heating-card`) — every room on one temperature scale: where it is against
  its target, the valve opening its heads report (or *pump* for a floor), what it is doing; under them how
  many rooms ask, their mean and the outdoor temperature. A row opens the room's details.
- **Heat characteristic** (`klimo-heat-loss-card`) — the house's heat loss in W/K with the days it comes
  from, the heat needed at −10 °C and −20 °C and the outdoor temperature above which no heating is needed
  (see [Consumption and cost](#consumption-and-cost)).
- **Boiler cycles** (`klimo-cycles-card`) — a source's runs over the last 24 hours (the gas boiler unless
  `source:` names another) with the pumps that run with it (a floor's that follows it, a manifold's it feeds), the hourly outdoor temperature,
  the starts per hour and the run, pause and short-run (under 5 min) figures. Short runs and hours with
  three or more starts show in yellow.
- **Thermal inertia** (`klimo-inertia-card`) — how fast the house cools without heat. It looks at the night
  pauses of the last ten days: no source ran for three hours or more between 22:00 and 06:00, counted from
  an hour after the last run (radiators and a floor still give their heat). In a pause the rooms' mean
  temperature falls towards where it would settle without heat — the outdoors, hour by hour, plus what
  the house's gains hold it above them (at night half of the daily gains the heat characteristic shows):
  T → T∞ + (T − T∞)·e^(−t/τ). Each pause that falls at least 0.3 K gives a τ, the median of the last ten is
  the house's time constant, and τ × the heat loss its heat capacity. From the rooms' temperature now it
  draws the next 12 hours at 0, −10 and −20 °C outdoors and tells how long the house takes to fall to 18 °C
  and 16 °C (under six hours to 16 °C in red).

Their data comes from `sensor.klimo_stats`, which the add-on refreshes every 5 minutes from Home
Assistant's statistics and its own run records; a widget waits for it after the add-on starts.

## Native entities

All entities belong to one **Klimo** device and use the notification language for their names. Entity
ids are pinned when they are created; renaming a room does not change them.

| Entity | Purpose |
|---|---|
| `climate.klimo_<room>` per room | Current temperature and humidity, target (low/high between seasons), modes `off` / `auto` / `heat` / `cool` / `heat_cool` by season, presets = profiles, action. `auto` resumes the schedule, `heat` / `cool` / `heat_cool` switch to manual control, `off` switches the room off; a target lasts per Settings (until the next slot by default) or stays manual in a manual room; a preset sets the room profile until the next slot, `none` clears it. |
| `select.klimo_<room>_control` | The room's mode: `Schedule`, `Manual`, `Off` ([Manual control](#manual-control)). |
| `sensor.klimo_<room>_temperature` | Klimo's aggregated room temperature (recorded; the room chart uses it when the room's own sensors are not recorded). |
| `sensor.klimo_<room>_target` | The effective target (recorded; the target band in the charts). |
| `sensor.klimo_<room>_humidity` / `_dew_point` | With humidity sensors. |
| `binary_sensor.klimo_<room>_heat_demand` / `_cool_demand` | The room asks for heat or cold. |
| `binary_sensor.klimo_<room>_window` | The effective window state (contacts or a temperature drop). |
| `sensor.klimo_<room>_state` | heating, cooling, holding, window, off… (diagnostic). |
| `button.klimo_<room>_resume_schedule` / `_boost` | Back to the schedule (ends manual, temporary and off changes); +1° for 30 min. |
| `select.klimo_house_profile` | The house profile; selecting one sets it until the next slot. |
| `select.klimo_season_mode` | `auto`, `heat`, `cool`, `off`. |
| `sensor.klimo_season` | `heating`, `neutral`, `cooling`. |
| `sensor.klimo_outdoor_average` | The average the season follows. |
| `sensor.klimo_active_source` | The lead source, or `none`. |
| `binary_sensor.klimo_heat_demand` / `_cool_demand` | Any room asks. |
| `binary_sensor.klimo_problem` / `sensor.klimo_alerts` | An open warning or critical alert / the count. |
| `sensor.klimo_power_used` | kW drawn by Klimo's electric sources (with energy entities set up). |
| `switch.klimo_schedule` | On = the house follows the schedule, off = the house schedule is paused on the current profile. |
| `button.klimo_resume_schedule` / `button.klimo_resync` | Resume the schedule for the whole house — the house profile change and every room's manual or temporary change; rooms switched off stay off / resend every target. |
| `binary_sensor.klimo_source_<id>` | A source runs; attributes: mode, role, since, power, supply, COP, fault. |
| `binary_sensor.klimo_pump_<circuit>` | A pump of the circuit runs; attributes: reason, run-on deadline. |
| `binary_sensor.klimo_trigger_<id>` | A trigger holds. |
| `switch.klimo_source_<id>_allowed`, `switch.klimo_rule_<id>`, `number.klimo_bivalent_point` | Opt-in (Settings → Behaviour → Settings as Home Assistant entities); accepted only from administrators. |
| `sensor.klimo_hub`, `sensor.klimo_<room>_card`, `sensor.klimo_reply`, `sensor.klimo_stats` | Transport for the Lovelace cards (diagnostic). |

Availability uses a last-will message on `klimo/status`: when the add-on stops, every entity shows
*unavailable*. Entities that no longer exist are removed from Home Assistant, also across restarts.

### Recorder

History comes from the Home Assistant recorder. The room's **Today** chart is rebuilt from the
room's own temperature and humidity sensors, combined as the room combines them, so keep them
recorded; Klimo's `sensor.klimo_<room>_target` draws the target band of the elapsed day, and
`sensor.klimo_<room>_temperature` stands in only for a room whose own sensors are not recorded.
With `log_level: debug`, every day read writes one line with the entities, their readings and the
source used. Keep `sensor.klimo_<room>_temperature` recorded too: the heat characteristic and the thermal
inertia read the rooms from its statistics.
Exclude the card transport sensors; they change often and carry large attributes:

```yaml
recorder:
  exclude:
    entity_globs:
      - sensor.klimo_hub
      - sensor.klimo_reply
      - sensor.klimo_stats
      - sensor.klimo_*_card
```

## Backup & restore

- With the default SQLite driver everything lives in `/data` and is included in Home Assistant backups.
  Before a backup Klimo flushes its memory, pauses its writes and folds the write-ahead log into the
  database file, so the copy is complete; writing resumes afterwards (or after 10 minutes at the latest).
- With MariaDB/PostgreSQL the data lives in your database server and is **not** part of the add-on
  backup — back the database up on its own.
- Settings → Backup: download the whole configuration (rooms, profiles, schedules, sources, triggers,
  notifications) as one JSON file, and restore it. The file never contains secrets (the Telegram token
  and database passwords stay in the add-on options); the journal and history are not included. A
  restore is checked completely before anything is written.

## Fail-safe

| Failure | Behaviour |
|---|---|
| A room sensor | Left out; the room is counted from the others; valve readings as the last fallback. |
| An outdoor sensor | Left out; the other outdoor sensors carry on. With none left: held 30 min, then the weather entity. The heat pump is never stopped for missing data; the season stays where it is. |
| A source | Fault → the next source on the same tick → critical notification → retry after 15 min. |
| A valve | 3 attempts, a warning, then a background retry every 15 min. |
| Home Assistant ≤ 2 min | Carry on with the last states. |
| Home Assistant > 2 min | Decide for the UI, send nothing; relays with a watchdog drop within 15 min by design. After 10 min Klimo's own Telegram bot reports it. On reconnect: re-subscribe, compare every device, resend where needed. |
| MQTT | Control unaffected; entities unavailable; cards say *Klimo is offline*. Reported after 5 min. |
| Database writes | Klimo continues from memory and retries every 5 s; commands are still sent. |
| Another writer | Detected from Home Assistant's context; two conflicting writes in 30 min → back off 10 min and a warning naming the entity and whether it was an automation or a person. |
| Klimo stops | Relays with a watchdog drop within 15 min; valves get their own sensor back with the current target; the MQTT entities go unavailable. |
| Klimo restarts | Reality is adopted: a source still on keeps its minimum run; a source that dropped while Klimo was away gets its whole minimum pause, counted from when it really stopped; one switched on by someone else starts a fresh minimum run; pump run-ons and valve retries continue; expired manual changes are removed. |

Guidance:

- Keep the **boiler's own frost protection** enabled — it works when neither Home Assistant nor Klimo
  does.
- A boiler relay is only switched on and off. When the add-on is stopped it switches the boiler off;
  if Klimo or Home Assistant goes down, the relay keeps its last state and the boiler's own
  thermostat and limits keep working.
- For heat pumps and air conditioners controlled through a `climate` entity, the device keeps its own
  regulation when Klimo is away.

## Security

Home Assistant rates the add-on **8 of 8**: the panel is reached only through Ingress, the add-on asks for
no extra privileges, and it ships its own AppArmor profile (`apparmor.txt`, loaded by the Supervisor with
the add-on). The profile describes what Klimo needs:

- the network — Home Assistant, the Supervisor, MQTT, an external database, Telegram;
- reading the add-on image and running the programs in it (node, Docker's init, the backup hook);
- reading `/data/options.json` and what node needs from `/proc` and `/sys`;
- writing only the database in `/data` (`klimo.sqlite` and its `-wal`, `-shm`, `-journal` files), SQLite's
  temporary files in `/tmp` / `/var/tmp`, and `www/klimo-cards.js` in the Home Assistant config folder
  (creating `www` when it is missing).

The profile runs in **complain mode**: nothing is refused, an access outside these rules is only logged.
A profile that refuses something unforeseen stops the add-on — and with it the heating control — so it
will be switched to enforcing only after real installs have shown that the rules cover everything Klimo
does. (0.2.0 enforced it and did not start: Docker's init could not run the base image's entrypoint.)

An access outside the rules is logged by the host, not by Klimo: Settings → System → Logs, source
**Host** (or `ha host logs`) shows a kernel line such as

```
audit: type=1400 audit(1761134400.123:57): apparmor="ALLOWED" operation="open" class="file" profile="local_klimo" name="/homeassistant/secrets.yaml" pid=2154 comm="node" requested_mask="r" denied_mask="r" fsuid=0 ouid=0
```

`profile` ends in `_klimo`, `name` is the path and `requested_mask` what was asked (`r` read, `w` write,
`x` run). Please report such a line: it means Klimo touches a path the profile does not know yet.

## Migrating from automations

Klimo writes every entity it controls; an automation writing the same entity fights it. Disable before
you switch a room over:

- "Floor pump on with the boiler, off 10 min later" → a floor circuit that runs as a whole with its
  source, with a 10-min run-on.
- `generic_thermostat`, Better Thermostat or a scheduler on the same valves, relays or air conditioners.
- "Valve down when the window opens" → the room's window reaction.
- "Boiler on when any valve asks for heat" → room requests and the heat chain.
- The valves' own open-window detection → leave it to Klimo (**Switch off the valves' own "open window"
  detection**).

Automations that only read Klimo's entities (`binary_sensor.klimo_heat_demand`, `sensor.klimo_season`,
the `klimo_event` event) are welcome.

## Troubleshooting

- **A card says it is waiting for Klimo data** — check Settings → Devices & Services → MQTT → **Klimo**: entities that
  are *disabled* have no state, so the cards cannot see them (they land disabled when *Enable newly added
  entities* is off for the MQTT integration). If there are none at all, check that Home Assistant's MQTT
  integration uses the same broker as the add-on (Settings → Integrations in Klimo shows it).
- **The card resource is missing** — on storage dashboards Settings → Integrations → Dashboard cards
  shows the status and **Install again**; on YAML dashboards add the resource by hand.
- **A room does not heat** — open the room: *Why it heats / waits / cools* names the reason (inside the
  band, a window, the source's minimum pause, the season, a trigger, the dew point). The decision journal
  shows the history.
- **A valve is "not confirmed"** — weak signal or a sleeping battery valve. Check the LQI on the Devices
  page, add a mains-powered Zigbee router nearby, then **Retry now**.
- **Something keeps switching the pump or boiler back** — see the *Changed by something else* warning and
  [Migrating from automations](#migrating-from-automations).
- **Temperatures in °F** — supported for display and for devices reporting °F; Klimo calculates in °C.
  If Home Assistant reports units it cannot convert, control pauses and a banner says so.
- **Telegram stops answering buttons** — another program polls the same bot token (often HA's
  `telegram_bot` integration); use one or the other.
- **`apparmor="ALLOWED"` lines for `_klimo` in the host log** — Klimo touched a path its AppArmor profile
  does not list yet; nothing was blocked, but please report the line (see [Security](#security)).
- **The consumption chart is empty** — the meter has no state class, so Home Assistant keeps no
  statistics for it: set `state_class: total_increasing` (a power sensor: `measurement`) in its
  integration or with `homeassistant: customize:` (see [Consumption and cost](#consumption-and-cost)).
- **The signal shows «—»** — nobody reports the link quality: Zigbee2MQTT adds its link-quality entity
  disabled, and without MQTT Klimo cannot hear it directly. Enable the entity or connect MQTT; «—» means
  unknown, not weak.
