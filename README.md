# Airport Data

Airport data for the VATSIM France tools, maintained by the vACC and edited through pull requests.

| Folder | Content | How it is edited |
|---|---|---|
| [`runways/`](runways/) | Runway geometry of the French airports and of the foreign airports next to the border: ends, true headings, thresholds, lengths | Generated at each AIRAC |
| [`runway-use/`](runway-use/) | How runways are used: preferred configurations, conditions, restrictions, closures and linked airports, one file per FIR | By hand |
| [`positions/`](positions/) | Control positions and the airports each one is responsible for, one file per FIR | By hand |
| [`schemas/`](schemas/) | JSON Schemas of the datasets | Generated |
| [`tools/`](tools/) | `airport-data.mjs`: checks the datasets and generates their schemas | Generated |

aras, the vACC runway assignment service, reads the runway data to decide which runways are in use. CoStarter reads the positions to set up a control session.

## Checking a change

Only Node 24 is needed; there is nothing to install.

```sh
node tools/airport-data.mjs validate      # or: npm run validate
```

It prints a summary when everything is valid, or every problem with its file and key:

```
runway-use/LFBB.toml: LFBD.choice.3.runways: runway 12/30 does not exist at LFBD
1 problem found
```

Every pull request runs the same check. Problems appear as annotations on the changed files.

## Runway database

`runways/` holds one file per ICAO prefix. `LF.json` lists the French airports; the others list the foreign airports the French sector files also describe, which positions need for their arrivals (`runways_only`): `LS.json` (Geneva, Zurich, Bern, Les Eplatures), `EL.json` (Luxembourg), `EB.json`, `ED.json`, `EG.json` (Jersey, Guernsey) and `LE.json`. Each file lists each airport with its position, name and runways. Each runway has its two ends, with the true heading (computed from the threshold coordinates) and the threshold position, plus its length. Each file records the AIRAC cycle it was generated from. Their schema is `schemas/runways.schema.json`.

An airport is defined in one file only. A foreign airport needs no runway-use rules: aras decides it from its published ATIS, or its longest runway facing into the wind.

The files are generated. Do not edit them by hand: see [CONTRIBUTING.md](CONTRIBUTING.md#airac-update) for the AIRAC update.

## Runway use

Runway use is written in TOML, in `runway-use/<FIR>.toml`. Each file starts with this line, which gives validation and help in editors that support it (for example VS Code with the *Even Better TOML* extension):

```toml
#:schema ../schemas/runway-use.schema.json
```

An airport is defined in one file only. An airport without an entry has no runway-use rules; a tool reading this data then applies its own default. aras, for example, uses the longest runway facing into the wind.

### Choices

Each airport lists **numbered choices**. Choice 1 is the first choice, and the first **usable** choice is the one in use. A choice is usable when:

- its `when` condition holds,
- none of its runways is unavailable,
- every runway is within the wind limits.

```toml
[defaults]                 # applies to every airport of this file
timezone = "Europe/Paris"
max_tailwind = 5           # kt, gusts included
max_crosswind = 20         # kt, gusts included

[LFBD.choice.1]
note = "Main runway, into wind"
runways = ["05/23"]
max_crosswind = 15

[LFBD.choice.2]
note = "Crosswind runway"
runways = ["11/29"]
```

Here LFBD uses 05/23 facing into the wind until the crosswind goes above 15 kt, then 11/29.

- `runways = ["05/23"]` means that runway, **facing into the wind**. `runways = ["23"]` means that direction only.
- Several runways on one line are used together: `runways = ["07L/25R", "07R/25L"]`.
- For different arrival and departure runways, use `arr` and `dep` instead of `runways`:

  ```toml
  [LFPG.choice.1]
  name = "WEST"
  arr = ["26L", "27R"]
  dep = ["26R", "27L"]
  ```

- Gaps in numbering are fine (10, 20, 30…), which leaves room to insert a choice later.
- `max_tailwind` and `max_crosswind` can be set in `[defaults]`, on an airport or on a choice. The most specific value wins.

### Conditions

`when` takes a condition written as a short sentence:

```toml
[LFBD.choice.1]
note = "Night noise procedure"
arr = ["23"]
dep = ["05"]
when = "time 22:00-06:00 and wind < 5"
```

| Write | Meaning |
|---|---|
| `crosswind 05/23 >= 15`, `tailwind 23 > 5`, `headwind 27 < 3` | Wind component on a runway, in kt. Crosswind also accepts a runway pair |
| `wind < 5` | Wind speed in kt, gusts included |
| `wind from 000-135`, `wind from 341-159` | Wind direction in degrees, as in the METAR, both ends included. A range may cross north |
| `visibility < 1500`, `rvr < 550`, `ceiling < 300` | Metres, metres, feet |
| `lvo` | Low-visibility operations (see below) |
| `time 22:00-06:00` | Local time of the airport, may cross midnight |
| `and`, `or`, `not`, `( )` | Combine conditions |

Comparisons are `<`, `<=`, `>` and `>=`. A value that is not reported (no RVR, no METAR…) makes its comparison false. The absence of a ceiling counts as an infinitely high ceiling. A calm or variable wind has no direction, so no `wind from` range holds for it; METARs report north as 360, so `000-135` stops short of north and `316-360` reaches it. `lvo` can be defined in `[defaults]` or on an airport and defaults to `rvr < 550 or visibility < 550 or ceiling < 200`.

### Unavailable runways

```toml
[[LFBD.unavailable]]
runways = ["11/29"]
when = "lvo"
note = "No LVP on 11/29"

[[LFBD.unavailable]]
runways = ["11/29"]
from = 2026-10-01T00:00:00Z
to = 2026-10-12T23:59:00Z
note = "NOTAM A1234/26"
```

A runway is unavailable while all the given `when`, `from` and `to` hold (`from` included, `to` excluded). With none of them, it is closed permanently.

### Linked airports and weather stations

```toml
[LFPN]
follow = "LFPO"               # always face the same way as LFPO
metar = ["LFPN", "LFPV"]      # first fresh METAR is used
```

`follow` takes priority over the wind: only a closed runway can prevent it. Without `metar`, an airport uses its own METAR, else the nearest one within 30 NM.

An airport that faces its neighbour's way only in some conditions gives `follow` a condition:

```toml
[LFPO]
follow = { icao = "LFPG", when = "wind < 5" }   # LFPG's way in light winds
```

While the condition holds, the airport follows as above. Otherwise it is decided by its own choices, as if it had no `follow`. The condition is evaluated on the airport's own weather, like any `when`.

### Instrument approaches

Some airports have a published instrument approach to one end only. An IFR arrival cannot be given the other end whatever the wind, because the procedures for it do not exist, so arrivals stay on the end that has one and the other direction is worked with a visual approach or circling.

```toml
[LFBA]
instrument_approaches = ["29"]   # the only end with a published approach
```

Arrivals are confined to these ends after a configuration is chosen, so no choice has to remember the constraint and none can put arrivals somewhere unusable. Departures still follow the wind, which is what puts the two in opposite directions:

| Wind at Agen | Departures | Arrivals |
|---|---|---|
| 290/10 | 29 | 29 |
| 110/12 | 11 | 29 |

Omit the setting when every end has an approach, which is the common case. A controller who publishes an ATIS landing the other way is not overruled: that is the visual approach this setting is about, so aras reports it as a warning and uses what the ATIS says.

### Stability settings

These can go in `[defaults]` or on an airport:

| Setting | Default | |
|---|---|---|
| `hysteresis_margin` | `3` | Knots below the limits needed to go back to a better choice |
| `lookahead_hours` | `2` | Hours of forecast a better choice must stay usable for before switching to it |
| `established_tailwind_hours` | `3` | Hours a forecast tailwind must last before a choice gives way to one without tailwind. Also allowed on a choice; `0` disables it |

The configuration in use stays while it is usable. Going back to a better choice needs the wind to be under the limits minus the margin, and the forecast to agree. A tailwind within `max_tailwind` is only tolerated while it is temporary or variable. When the forecast keeps a tailwind from a defined direction on a runway for `established_tailwind_hours`, and another choice is usable without one, that other choice is used. Set `established_tailwind_hours = 0` on a choice that deliberately accepts a tailwind, such as a night noise procedure.

## Control positions

`positions/<FIR>.toml` says which airports a control position is responsible for, and on what terms. CoStarter reads it to set up a session: it writes the position's login details into EuroScope, sets the runways of every airport listed, and offers an ATIS for the airports the position controls.

Each file starts with this line, which gives validation and help in editors that support it:

```toml
#:schema ../schemas/positions.schema.json
```

Tower, ground, delivery and ramp are not listed: they are responsible for the airport their callsign names, and need no entry. Approach and centre do, because their area is wider than their callsign and a EuroScope profile cannot describe it — a profile has nine fast keys, while Marseille centre reaches more than twenty airports.

```toml
[[position]]
match = ["LFBO_APP", "LFBO_*_APP"]
airports = ["LFBO", "LFBA", "LFMK"]
```

| Key | | |
|---|---|---|
| `match` | required | Callsigns this entry covers. `*` matches any run of characters |
| `airports` | see below | Airports the position controls, top-down, most important first |
| `runways_only` | see below | Airports somebody else controls, whose runways the position needs for its arrivals |
| `profile` | optional | EuroScope profile name, where it cannot be worked out from the callsign |
| `note` | optional | Free text, for example the agreement this follows |

An entry needs `airports`, `runways_only` or both.

### Matching callsigns

`*` is the only wildcard and stands for any run of characters, so `LFPO_*_APP` covers `LFPO_W_APP` but not `LFPO_APP`: the underscores around it are literal. List both forms when a position also exists undivided.

An exact callsign always wins over a pattern that also covers it, and between patterns the one with fewer wildcards wins, then the longer one. A single split can therefore be given its own entry without being carved out of the family pattern it falls under.

### Controlled airports and runways only

A position relates to an airport in one of two ways.

- **It controls it**, top-down: the airport goes in `airports`. Its runways are set for departures and arrivals, and its ATIS can be run from this position.
- **Somebody else controls it**, but the position still needs its runways so that its arrivals are configured in the EuroScope tags: the airport goes in `runways_only`. It is set active for arrivals only, with its arrival runways, and never gets an ATIS from this position, because running an ATIS needs top-down.

```toml
[[position]]
match = ["PAR_APTE_CTR"]
runways_only = ["LFPG"]
```

An airport is in one list or the other, never both.

Centre positions list in `airports` every field they control when no approach is open beneath them. PAR_CTR therefore lists LFPG, which it controls top-down while Roissy approach is closed.

### Priority and ATIS

Only four ATIS can be published at once, so `airports` is an order rather than a set: the first four that publish one are what the controller is offered. `runways_only` takes no part in it.

A controlled airport whose ATIS this position should not run is written as a table, `{ icao = "LFAT", atis = false }`. Its runways are still set both ways, since the position still controls it. An airport vATIS has no station for needs no mark: there is no ATIS to offer anyway.

Airports that must face the same way are linked in [`runway-use/`](#linked-airports-and-weather-stations) with `follow`, not here: that link holds whoever is controlling.

## Generated files

Do not edit these by hand:

- `runways/*.json`: see [the AIRAC update](CONTRIBUTING.md#airac-update).
- `schemas/*.json` and `tools/airport-data.mjs`: exported together from aras, where the data format and its checks are developed. The first line of the tool names the aras version and commit it comes from.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Commits follow [Conventional Commits](https://www.conventionalcommits.org).
