# Vigie cards

Two dashboard cards for Home Assistant, companions of the
[Vigie](https://github.com/ovander/ha-vigie) integration, in one download:

- **Vigie traffic map** (`custom:vigie-traffic-card`): every AIS target around your boat on
  one map, threats highlighted with their closest point of approach, range rings and the
  anchor watch;
- **Vigie anchor watch** (`custom:vigie-anchor-card`): the anchor watch in the cockpit, with
  the distance against the radius, the alarm, the swing circle and the drop / raise /
  radius buttons ([Anchor card](#anchor-card));
- **a ready-made Vigie dashboard** with both, for your boat, from two lines to paste
  ([way A](#3-put-the-maps-on-a-dashboard)).

> **Status: beta (P6, P7).** The traffic map and its visual editor work, checked in Home
> Assistant 2026.2.3 with Vigie's bench scenarios and with map tiles in the owner's lab;
> the anchor card works, with its swing track and visual editor; the ready-made dashboard
> works (from 0.2.0-beta.4); *Drop again here* during a drag alarm from 0.2.0-beta.5; the
> boat's track on the traffic map from 0.2.0-beta.6; *Recenter* checked against GPS noise,
> with the measured swing and a radius from it, from 0.2.0-beta.7. The on-board checks are still to do.

## Traffic map: what it shows

- **Your boat**, oriented on its heading (else its course), with a course vector of
  `vector_minutes`, and range rings. Under the map: its position in degrees and minutes,
  SOG, COG and heading, and whether the position is current; tap the boat for the same
  details, with the position also in decimal degrees (`43.501917, 7.250000`, ready to paste
  into a charting app or Vigie's `vigie.drop_anchor`). When the GPS position is lost, the line says since when and the boat stays drawn,
  faded, where it was last seen.
- **Every AIS target** Vigie lists (the 50 nearest): a triangle oriented on heading or
  course, with its vector; a circle when stopped or without a course. Dark for Class A,
  grey for Class B, faded when the last report is more than 3 minutes old.
- **Threats** in red, with a dashed line to the point of closest approach and a label
  `NAME: CPA 0.45 NM in 2.7 min`. The card border turns red while `collision_risk` is on.
- **The anchor** and its swing circle while the anchor watch is on, red when the alarm is.
- **Your boat's track**, as an option (from 0.2.0-beta.6): `track_hours: 6` draws the last
  6 hours behind the boat (up to 24), from Home Assistant's history, so it survives a page
  reload. **Off by default**, also on the ready-made dashboard: see
  [Turn on the boat's track](#turn-on-the-boats-track). Needs the recorder, on by default,
  to keep the boat's tracker.
- **Details** when you tap a target: MMSI, class, ship type, length, SOG, COG, heading,
  distance, CPA, TCPA, age of the last report.
- The map follows your boat; panning stops following, the ⌖ button resumes it. Names are
  shown on every target from `label_zoom`, always on threats. English and French.

Positions are those of Vigie's list, refreshed every 5 seconds; the card does not
extrapolate between refreshes.

## ⚠️ Safety

An aid to awareness on a dashboard, **not a navigation display**: no chart, no depths, a
picture refreshed every few seconds that stops when the browser sleeps. Keep a proper
lookout and use your chartplotter or charting software to navigate.

## Requirements

- Home Assistant 2026.2.0 or later: from 2026.11 it installs community cards itself (the
  *Marketplace*); before 2026.11, with [HACS](https://hacs.xyz) installed.
- [Vigie](https://github.com/ovander/ha-vigie) 0.3.0-beta.1 or later, set up with your
  boat (*Settings → Devices & services* lists **Vigie** with your boat under it);
  0.4.0-beta.1 or later for the anchor card's *Recenter* and *Move the anchor*.

## Installation, step by step

Vigie (the integration) and Vigie cards (this dashboard part) are **two separate
downloads**. Install Vigie first, following its README.

### 1. Download Vigie cards

**Home Assistant 2026.11 or later: the Marketplace.**

1. Settings → **Marketplace** → **Add from link** (top right). *GitHub link*:
   `ovander/ha-vigie-card` → **Add** (if it asks for the type: *Dashboard*). The first time,
   the Marketplace asks you to connect GitHub: open the link it shows, sign in and enter
   the code.
2. Allow beta versions (Vigie cards only has betas for now): Settings → Devices & services →
   **Marketplace** → the **Vigie cards** device. Its **Pre-release** switch is hidden at
   first: open the entities not shown, select *Pre-release*, ⚙ settings → **Enabled** →
   Update. Then turn the switch **on**.
3. Settings → Marketplace → **Vigie cards** → **Install**, and confirm. If a repair asks you
   to restart Home Assistant (no `www` folder yet), do so.
4. Reload the page **without the cache**, as in step 6 below.

**Home Assistant 2026.2 to 2026.10: HACS.**

1. Open **HACS** in Home Assistant's sidebar.
2. Top right, **⋮ → Custom repositories**.
3. *Repository*: `https://github.com/ovander/ha-vigie-card`; *Type*: **Dashboard** (not
   *Integration*). Click **Add**, then close the window.
4. In HACS's search box, type **Vigie cards** and open it.
5. Click **Download** (bottom right). Vigie cards only has beta versions for now: if the
   window offers an older version than the
   [latest release](https://github.com/ovander/ha-vigie-card/releases), turn on
   *Show beta versions* and pick the newest `v…-beta.…`. Click **Download**.
6. Reload the page **without the cache**: Ctrl+Shift+R (Windows, Linux) or Cmd+Shift+R
   (Mac). In the phone app: *Settings → Companion app → Debugging → Reset frontend cache*,
   then close and reopen the app.

You do not need to restart Home Assistant: the cards are a file the browser loads. The
Marketplace (or HACS) adds that file to the dashboards' resources by itself (step 2 checks
it). Updating to Home Assistant 2026.11 moves HACS into the Marketplace by itself: the cards
stay installed and keep their updates (turn on *Pre-release* if no new beta is offered).

### 2. Check that the file is loaded (optional)

*Settings → Dashboards → ⋮ (top right) → Resources* lists
`/local/community/ha-vigie-card/vigie-traffic-card.js` (Marketplace) or
`/hacsfiles/ha-vigie-card/vigie-traffic-card.js` (HACS; still served from 2026.11), type
*JavaScript module*. Before Home Assistant 2026.6, the *Resources* entry needs *Advanced
mode* in your user profile (click your name, bottom left). If the line is missing, add it
with **+ Add resource**, then reload as in step 1.6.

### 3. Put the maps on a dashboard

Pick one of three ways. The first is the simplest.

**A. The ready-made Vigie dashboard (two lines to paste).** It finds your boat by
itself: nothing to rename.

1. *Settings → Dashboards → **+ Add dashboard** → New dashboard from scratch*. Title:
   `Vigie`; icon: `mdi:sail-boat`. Click **Create**.
2. Open **Vigie** in the sidebar. Click the **pencil** (top right), then
   **⋮ → Raw configuration editor**.
3. Delete everything in the editor and paste:

   ```yaml
   strategy:
     type: custom:vigie
   ```

4. Click **Save**, then the **×** (top left).

The dashboard shows your boat: the traffic map and, beside it (under it on a phone), the
anchor card. With several boats there is one tab per boat; to keep a single one, add a
line `boat: Garnet` (your boat's name) under `type: custom:vigie`.

The dashboard rebuilds itself on every load, so it follows Vigie: there is nothing to
maintain. To change a card yourself (its height, the tiles, a sea-mark overlay), click the
pencil, then **⋮ → Take control**: Home Assistant turns the generated cards into an
ordinary dashboard that you edit like any other, and that no longer rebuilds itself.

**B. A Vigie tab in a dashboard you already have.** Open that dashboard, click the
pencil, then **⋮ → Raw configuration editor**, and add at the end of `views:` (keep the
two-space indentation of the other views):

```yaml
  - title: Boat
    path: boat
    icon: mdi:sail-boat
    strategy:
      type: custom:vigie
```

**C. Card by card.** On any dashboard, click the pencil, then **+ Add card**, type
**Vigie** in the search box and choose *Vigie traffic map* or *Vigie anchor watch*. The
editor fills in your boat's entities; click **Save**. The configuration of each card is
below.

### Turn on the boat's track

The track is off until you set how many hours to draw. It is an option of the **traffic
map** (the anchor card has its own swing track, on by default).

**On a dashboard you made (ways B or C):**

1. Open the dashboard, click the **pencil** (top right).
2. On the traffic map, click **Edit**.
3. In the editor, below *Map height*, set **Boat track** (*Trace du bateau* in French)
   to the number of hours, for example `6` (at most 24; `0` turns it off).
4. Click **Save**, then **Done**.

In YAML (the editor's ⋮ → *Edit in YAML*), add the line `track_hours: 6`.

**On the ready-made Vigie dashboard (way A):** its cards are built on every load, so they
cannot be edited as they are, and their track is off. Click the **pencil**, then
**⋮ → Take control**, and follow the steps above. The dashboard becomes an ordinary one:
it no longer rebuilds itself when you add a boat.

**No *Boat track* field in the editor?** The cards installed are older than 0.2.0-beta.6:
update them (Settings → Updates, or the Marketplace page of *Vigie cards*), then reload
the page without the cache (step 1.6).

### Troubleshooting

| What you see | What to do |
|---|---|
| *Vigie traffic map* is not in the card list, or a red box `Custom element doesn't exist: vigie-traffic-card` (or `…-anchor-card`, or `custom:vigie` on a dashboard) | The browser has not loaded the file: check step 2, then reload without the cache (step 1.6). On a phone, reset the app's frontend cache |
| The Marketplace finds no version to install | Turn on the repository's *Pre-release* switch (step 1, Marketplace, point 2): Vigie cards only has betas |
| HACS shows no *Vigie cards* | The custom repository was added with the wrong type: remove it in *Custom repositories* and add it again with type **Dashboard** |
| The dashboard says *No Vigie boat found* | Vigie is not set up yet, or not loaded: check *Settings → Devices & services → Vigie*, then reload the dashboard |
| `Entity sensor.….ais_targets not found` in a card | The entity names differ from the example: use the visual editor (pencil on the card), which lists your boat's entities, or way A |
| No *Boat track* field in the traffic map's editor, or no track drawn | Update the cards to 0.2.0-beta.6 or later and reload without the cache; then set *Boat track* to some hours ([Turn on the boat's track](#turn-on-the-boats-track)). On the ready-made dashboard, take control first |
| Grey map with the boat and targets drawn | The map tiles cannot be loaded (no internet on board): the picture is still right, only the background is missing |
| Empty map, `Own position unknown` | Vigie has no GPS position yet: check the receiver, or the replay on the bench |

The browser's console (F12) shows `VIGIE-CARD <version>` once the file is loaded: give that
version when asking for help.

## Traffic map: configuration

Add the card from the dashboard editor (*Vigie traffic map*): the visual editor picks your
boat's entities. Or in YAML:

```yaml
type: custom:vigie-traffic-card
entity: sensor.garnet_ais_targets       # required
own: device_tracker.garnet               # required
collision_risk: binary_sensor.garnet_collision_risk
anchor: sensor.garnet_anchor_distance
vector_minutes: 6                        # course vectors, minutes
rings_nm: [0.5, 1, 2]                    # range rings, NM; [] for none
label_zoom: 13                           # label every target from this zoom
height: 400px
track_hours: 0                           # boat track drawn, hours (up to 24); 0 for none
tiles: https://tile.openstreetmap.org/{z}/{x}/{y}.png
# overlay: https://tiles.openseamap.org/seamark/{z}/{x}/{y}.png
```

Replace `garnet` with your boat's name as it appears in its entity IDs.

## Anchor card

A second card in the same download, for the anchor watch in the cockpit:

- the watch's state in large type: *Watching*, *Waiting for position* or *Outside the
  circle* (before the alarm's 20 s delay ends), or in red
  *Dragging* / *Position lost* with the time it started;
- the distance to the anchor against the radius (`32 / 50 m`) and a gauge, amber from
  80 % of the radius, red outside;
- the bearing to the anchor, the largest distance since the drop and the time at anchor;
- a small map centred on the anchor, with the swing circle, your boat and its swing track
  since the drop (from Home Assistant's history, so it survives a page reload; at most
  `track_hours`, 6 by default);
- your boat's position, SOG, COG and heading, as on the traffic map;
- three buttons: **Drop anchor here** (at the boat's GPS position, with the current
  radius), **Raise anchor** (only after a confirmation: one tap never stops the watch), and
  the radius **−** / **+** by 5 m;
- two buttons to put the circle where the anchor really is (the boat has dropped back by
  the time the watch is on): **Recenter**, after 10 minutes at anchor, on the centre of the
  swing track, once the boat has really swung (at least a quarter turn, over 10 m or more;
  until then the card says *Not enough swing* and offers to place it by hand, since a boat
  lying still only shows GPS noise around itself); **Move the anchor**, by tapping the map
  where the anchor is (not the boat). Both draw the new circle dashed and ask before
  changing anything; the time at anchor and the radius are kept. Disabled while the alarm
  is on. *Drop anchor here* always puts the anchor at the boat's position. Needs Vigie
  0.4.0-beta.1 or later.
- during a drag alarm, **Drop again here**: the anchor has held again (re-anchored, or
  more chain out) and you want a new circle without raising the anchor first. It asks
  first, with the distance from the current anchor, then clears the alarm and centres a new
  circle, with the current radius, on the boat; the swing track starts again. Disabled when
  the alarm is *Position lost* (no position to drop at).

#### Anchor card buttons: when they work

| Button | Shown | Greyed out when… | What it does |
|---|---|---|---|
| **Drop anchor here** | watch off | no GPS position (*No GPS position*) | Anchor at the **boat's position**, with the current radius |
| **Raise anchor** | watch on | never | Stops the watch, after a confirmation |
| **Radius − / +** | watch on | at the limit (10 m or 500 m), or radius unknown | Radius by 5 m; applies at once |
| **Recenter** | watch on | an alarm is on, or the card cannot find the boat's Vigie device | The anchor from the swing (below), with the measured swing and an offer to set the radius from it. Even when active it may answer *Too soon* (under 10 min at anchor), *Not enough swing* or *The swing does not fit a circle inside the radius*, and offer *Place it by hand* |
| **Move the anchor** | watch on | an alarm is on, or no Vigie device | The **next tap on the map** is the anchor (not the boat) |
| **Drop again here** | **during an alarm only** | *Position lost* (nowhere to drop), no GPS position, or no Vigie device | Clears the alarm and centres a new circle on the boat, after a warning |

Why a button is greyed out:

- **An alarm is on:** *Recenter* and *Move the anchor* are blocked on purpose, since moving the
  circle must never clear a drag alarm. Use *Drop again here* (or *Raise anchor*).
- **No GPS position:** nothing can be dropped at the boat.
- **No Vigie device:** the card's `switch` is not Vigie's anchor watch switch; pick
  `switch.<boat>_anchor_watch` in the card's editor.

#### How *Recenter* finds the anchor

At anchor the boat swings around its anchor on a circle (chain plus boat length). The card
takes the boat's track since the drop and looks for the circle that best fits it, by least
squares: its centre is the anchor. It only trusts the result when the boat has really
swung:

- at least **10 minutes** at anchor and **20 track points**;
- the track **spans at least 10 m** and covers **at least a quarter turn** (90°) of the circle;
- the circle's radius is **10 m or more** and **no larger than the watch's
  radius**, and the points lie on it (average gap at most 20 % of the radius).

A boat lying still only shows GPS noise (±3–5 m) around itself, which would put the
"anchor" on the boat: in that case the card says *Not enough swing*. Wait for the boat to
swing with the wind or the tide, or use **Move the anchor** and tap where the anchor is.
Either way the new circle is drawn dashed with its distance from the current one, and
nothing changes until you confirm; the time at anchor and the radius are kept.

#### The measured swing and the watch radius

Vigie does not know your chain length: you set the watch radius yourself (chain out plus
boat length plus a margin for GPS noise). *Recenter* measures what the chain really gives:
the radius of the fitted circle is the distance from the anchor to the GPS antenna. The
question shows it, for example *Measured swing: 32 m*, and offers a second button,
**Recenter, radius 45 m**: the measured swing plus a 10 m margin, rounded up to the radius
step (5 m), within 10–500 m. Choose **Recenter** to keep your radius, or the second
button to set it from the swing in the same step. It is not offered when it equals your
radius, nor after **Move the anchor** (placing it by hand measures nothing). Let out more
chain later? Recenter again once the boat has swung on it.

These buttons are the only actions either card takes, through Home Assistant; the traffic
map never changes anything. To drop the anchor at a position read on the chartplotter,
use Vigie's `vigie.drop_anchor` action instead.

The card makes **no sound**: browsers block it and screens sleep. What wakes the crew is
Vigie's anchor alarm automation sending a critical notification to the phone (see Vigie's
README).

```yaml
type: custom:vigie-anchor-card
switch: switch.garnet_anchor_watch      # required; the other entities follow its name
# distance: sensor.garnet_anchor_distance
# alarm: binary_sensor.garnet_anchor_alarm
# radius: number.garnet_anchor_radius
# own: device_tracker.garnet
height: 260px
track_hours: 6                          # swing track drawn, hours; 0 for none
tiles: https://tile.openstreetmap.org/{z}/{x}/{y}.png
# overlay: https://tiles.openseamap.org/seamark/{z}/{x}/{y}.png
```

Or add it from the dashboard editor (*Vigie anchor watch*): its visual editor picks the
switch, and the other entities follow. The swing track needs Home Assistant's recorder
(on by default) to keep your boat's positions.

## Development

```bash
npm ci
npx playwright install chromium   # browser tests and smoke test
npm run check    # typecheck, unit + browser tests, build → dist/vigie-traffic-card.js, smoke
```

`dist/vigie-traffic-card.js` is committed (HACS installs it from the repository until a
release carries it): rebuild and commit it with every source change; CI checks it.

Specification: [HA-SAIL-SPEC-001 §9.7–§9.9](https://github.com/ovander/ha-vigie/blob/main/docs/HA-SAIL-SPEC-001.md)
and tests [HA-SAIL-TEST-001 §3.8–§3.10, §4.7–§4.9](https://github.com/ovander/ha-vigie/blob/main/docs/HA-SAIL-TEST-001.md)
in the Vigie repository.

## License

Apache-2.0. Leaflet (BSD-2-Clause) and Lit (BSD-3-Clause) are bundled in the release file
(about 195 KB, mostly Leaflet).
