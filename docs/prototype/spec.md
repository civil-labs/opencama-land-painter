# Spec: Land Painter prototype

| | |
|---|---|
| **Author / product owner** | Jackson |
| **Date** | 2026-12-31 |
| **Status** | Draft. Accepted when merged. |
| **Intent** | None. Started directly from a discussion with the owner on 2026-12-31. |
| **Part of** | civil-os's [assessment workflow](https://github.com/civil-labs/civil-os/blob/main/docs/assessment-workflow/intent.md) |
| **Depends on** | civil-os **v0.11.0** or later, for its [modeling datasets](https://github.com/civil-labs/civil-os/blob/v0.11.0/api/proto/public/README.md#modeling-datasets). A calculation module that doesn't exist yet ([Licensing](#licensing)). |

OpenCAMA Land Painter is a shared web app for drawing neighborhoods and setting
land values on a map, while seeing how well those values match sales. It
rebuilds the desktop app [Land Painter](https://github.com/JohnKossa/land_painter),
by John Kossa, on civil-os data. Its architecture and repo layout follow
[Model Runner](https://github.com/civil-labs/opencama-model-runner).

This spec covers the prototype. The order of the work goes in `plan.md`.
**"The original"** below means the desktop app, read at commit `0d76763`.

## For the reviewer

Decisions marked *proposed* are mine and need your review. Four things matter
most:

1. [The calculation module](#licensing) needs its author's agreement. Land
   values and metrics can't be built without it.
2. [The map](#the-map) is a new design. A speed test comes before anything is
   built on it.
3. [Without building costs](#building-costs), places with few vacant sales have
   little evidence for their rates.
4. [Open questions](#open-questions) are at the end.

## Problem

- **The original is for one person on one Windows computer.** Colleagues can't
  see the work, and it's saved as a file on that person's disk.
- **Its data is gathered by hand.** The user finds the files, says what each
  column means, and adjusts sale prices for time before starting.
- **Its results leave as loose files.** Nothing records which data they came
  from, so nobody can later show how a land value was reached.

## Success test

An appraiser, using only the browser on an ordinary office laptop, can:

1. sign in and start a project from a civil-os dataset;
2. choose which sales count, and see how prices were adjusted for time;
3. lasso parcels into a neighborhood, move its boundary, and undo that;
4. give it a land table, and see its ratio study change before applying it;
5. export the neighborhoods, land tables and land values.

A colleague can open the same project, see all of it, and duplicate it.

## Decisions

| Question | Decision |
|---|---|
| Architecture and layout | **Model Runner's**, unless this spec says otherwise (owner). |
| Size | **400,000 parcels** (owner). |
| Computers | **No graphics card is assumed.** They're mostly government-bought laptops and desktops (owner). |
| WebGL | *Proposed:* **the app must work without it**, since virtual desktops and locked-down browsers may not have it. |
| Database | **Postgres with PostGIS, the app's own.** DuckDB isn't used (owner). |
| Martin | **Left to the speed test** (owner). |
| Calculations | **Python**, in a separate AGPL-3.0 module imported unchanged, as Model Runner does with openavmkit (owner, if its author agrees). |
| Python's role | *Proposed:* **a calculation service as well as a job worker.** A job queue is too slow for a lasso or a rate preview. |
| Data | **civil-os datasets only.** There's no file upload. |
| Building costs | **No way to import them** (owner). civil-os will provide them. What needs them is built, and disabled until they're there. |
| Time-adjusted prices | **Made in the app** with openavmkit. A price index shared through civil-os comes later, with [its own intent](#time-adjusted-prices). |
| Sharing | *Proposed:* **the owner edits, everyone views, anyone can duplicate**, as in Model Runner. |
| Export format | *Proposed:* the draft [input sets format](https://github.com/civil-labs/civil-os/pull/251). |
| License | **MIT** for this repo. The Python image also contains AGPL-3.0 code ([Licensing](#licensing)). |

## What's in the prototype

| Area | In | Later |
|---|---|---|
| Neighborhoods | Lasso, reassign, split by a filter, merge, rename, delete, start from legal neighborhoods | Suggested boundaries |
| Land tables | Flat and marginal rates, adjustments, preview, apply to children | Proposed levels, fitted curves |
| Sales | Code rules, flags, time adjustment, table and map | |
| Metrics | Ratio study, uniformity (CHD), spatial clustering, land value above sale price, change from the previous roll, evidence per unit, a table of all neighborhoods | Compare tab, split check, market check |
| With costs only | Improved-sale evidence and land allocation ratios | |
| Output | Export | Registering sets with civil-os |
| AI | | The original's MCP tools |

## Architecture

```
browser ──cookie──▶ backend (Hono, tRPC) ──access token──▶ civil-os gateway
                     │     │      │
                     │     │      └──HTTP, internal──▶ calculation service (Python)
                     │     ▼                                │         │
                     │   Postgres + PostGIS ◀───────────────┤         │
                     │     ▲                                │         │
                     │     └────────── worker (Python) ─────┘         │
                     │                    │                           │
                     └──────────▶ shared volume ◀─────────────────────┘
```

- **The backend** serves the frontend, the API and map tiles. It checks who may
  do what, and it's the only part that changes a project.
- **The calculation service** answers in the same request: land values, metrics,
  previews and filters. It has no public port, never sees a user's token, and
  changes nothing. The backend checks access before calling it.
- **The worker** runs jobs from the queue: importing a dataset, adjusting prices
  and exporting.
- **The service and worker share one image** and codebase, and start with
  different commands.
- **The browser talks only to the backend** and the basemap's host.

### Repository layout

| Path | What |
|---|---|
| `apps/frontend` | The React app, built into the backend's image |
| `apps/backend` | The Hono server, tRPC routers, tiles and database migrations |
| `apps/worker` | The Python calculation service and worker, managed with `uv` |
| `packages/contracts` | Zod schemas shared by the frontend and backend, including land tables |
| `e2e` | Browser tests against the demo |
| `compose.yaml` | The whole stack, with a demo profile |

### Taken from Model Runner

These work as [its spec](https://github.com/civil-labs/opencama-model-runner/blob/main/docs/prototype/spec.md)
says, with the code copied and renamed: sign-in and sessions, the civil-os
client, dataset download, Procrastinate jobs, Drizzle migrations and database
roles, logging, serving the frontend, security headers, the demo's stand-in for
civil-os, CI, images and releases.

Sharing this code as a package is worth doing once two apps use it unchanged. It
isn't part of the prototype.

### The calculation service

- **It keeps recent datasets in memory,** read from the prepared files. These
  never change.
- **Each call names a project and its version.** The service reads that version's
  neighborhoods and tables from Postgres and keeps the latest. It can be
  restarted at any time without losing anything.
- **A preview sends the unsaved table** with the call. Nothing is saved.
- **Only what changed is recalculated:** editing one table revalues that
  neighborhood, not the county.
- **Slow figures come separately.** Spatial clustering takes longer with many
  sales, so the page shows the other metrics first.
- **An outdated call is dropped** when the user has already typed something newer.

## Data model

Besides Model Runner's `users`, `sessions`, `datasets` and `jobs`:

| Table | Holds |
|---|---|
| `parcels` | One row per dataset and parcel: a **parcel number** from 1, its civil-os ID, and its shape, with a spatial index |
| `projects` | Name, owner, dataset, settings, version, the project it was duplicated from |
| `neighborhoods` | A project's neighborhoods: key, parent, name, land table (JSON), whether it's deleted |
| `project_assignments` | Per project, one compact list of the neighborhood of every parcel |
| `project_actions` | Every change, in order, with what it takes to undo and redo it |
| `sale_decisions` | A project's flag for a sale, with an optional note |
| `price_adjustments` | A finished time adjustment: its settings, price indexes and adjusted prices' file |
| `exports` | A finished export: the project version, who asked for it, and its files |

- **Characteristics and sales stay in Parquet files,** made by the worker at
  import. Only shapes go in PostGIS.
- **The parcel number is only for speed,** in map tiles and assignments. It means
  nothing outside its dataset. Exports use civil-os IDs.
- **Assignments are one list, not 400,000 rows per project** (*proposed*). At two
  bytes a parcel that's 0.8 MB, which the browser and the service also need
  whole. It allows 65,535 neighborhoods, deleted ones included.

### Changes and undo

- **Every change is one action, in one transaction,** and raises the project's
  version. A change based on an older version is refused, as in Model Runner.
- **Undo and redo have no limit** and survive closing the page. A new change after
  an undo discards what could be redone.
- **Actions cover** neighborhoods, land tables and sale flags. Settings, such as
  the time adjustment, aren't undone this way.
- **Duplicating** copies a project as it is now, without its history.

## The map

The original loads every shape into the graphics card at once. That needs a good
one, and here the shapes would also cross the network. The original has a second
map for computers without one, and this design builds on its idea.

### Parcel-number tiles

At import, the worker draws the parcels into square tiles that hold a **parcel
number** in each pixel instead of a color. The browser colors each pixel by
looking up its parcel's neighborhood.

- **The work depends on the screen's size,** not the number of parcels.
- **A lasso sends only the parcels that moved.** The browser recolors the tiles on
  screen and downloads none again.
- **Tiles never change** for a dataset, so browsers can keep them.
- **They're compressed numbers, not PNG images.** Some browsers alter pixels read
  back from an image, to stop tracking, which would corrupt the numbers.
- **Neighborhood borders come from the same tiles:** a pixel is on a border when
  the one beside it is in another neighborhood.

### Zoom levels

| Zoom | Parcels | Dots |
|---|---|---|
| County | Colored areas, no outlines | Sales, highlighted parcels |
| Neighborhood | Colored areas, with neighborhood borders | Sales, highlighted parcels |
| Street | Exact shapes with outlines, from PostGIS vector tiles | Sales |

- **Parcels aren't drawn as dots.** Neighborhoods are areas, and a dot hides how
  large a parcel is.
- **Very small parcels may not show** when zoomed out, where one pixel covers
  several. A lasso still takes them.
- **Sales are thinned or grouped** where they're too dense to read.
- **Parcels that share a shape,** such as condo units, show as one. Clicking lists
  all of them, and a lasso takes them all.
- **Parcels with no shape** aren't on the map and can't be lassoed. They're
  counted, listed, and can be moved by a filter.

### Lasso

The browser sends the outline. PostGIS finds every parcel whose exact shape it
touches, and the backend applies the neighborhood rules below.

### Library and basemap

- **OpenLayers** (*proposed*), because it can draw both kinds of tile without
  WebGL. MapLibre, used by Model Runner and Record Keeper, can't.
- **The basemap is image tiles** from an address in the settings, or none. The
  MapLibre styles the other apps use won't work here.

### Speed test

This comes first. It runs on synthetic parcels, 400,000 of them with outlines as
detailed as real ones, on an ordinary office laptop with integrated graphics, and
again with WebGL turned off. **The targets are proposed:**

| What | Target |
|---|---|
| County view, first visit, on a 25 Mbit/s connection | 5 s |
| Panning or zooming, once tiles have arrived | 100 ms to repaint |
| Lasso of 5,000 parcels, from release to new colors | 1 s |
| Metrics after that lasso, or a rate preview, for one neighborhood | 1 s |
| Street-level vector tiles, six at once | 95% under 300 ms |
| Memory used by the browser tab | 500 MB |
| Preparing a dataset's tiles | 10 min |

It also settles:

| Question | How |
|---|---|
| Who serves vector tiles | The backend querying PostGIS, the same query through Martin, and tiles built at import. **The simplest that meets the target wins.** |
| OpenLayers or MapLibre | OpenLayers, if it meets the targets. MapLibre is measured for comparison, and is a choice only if the owner drops the need to work without WebGL. |
| Where zoom levels change | The furthest zoom at which vector tiles still meet the target |
| Which tiles to build at import | All of them, or the deeper ones when first asked for |

The metrics row waits for the calculation module. The others don't. If
parcel-number tiles miss their targets, the fallback is dots when zoomed out, as in
Model Runner.

## Importing a dataset

Downloading, checking and importing follow Model Runner. The worker prepares:

| Output | Holds |
|---|---|
| `parcels.parquet` | One row per parcel in effect on the dataset's legal date: characteristics, legal neighborhoods and previous values |
| `sales.parquet` | One row per sale and parcel, with characteristics on the sale's date |
| `parcels` table | Numbers and shapes |
| Parcel-number tiles | [Above](#parcel-number-tiles) |

- **Vacant** means the parcel had no building on the sale's date.
- **Previous land values** are civil-os's parcel values, which hold the land only.
  They're there when the dataset was made with a valuation.
- **Units:** civil-os stores metric. Tables work in acres, square feet or feet, or
  their metric equivalents.
- **Fields:** a rate or an adjustment can use any numeric column, such as area,
  frontage or an office's own `properties.*`. A field whose unit civil-os doesn't
  know is used as stored.

## Using the app

A project page has the map in the middle, with panels beside it for the selected
neighborhood, sales and all neighborhoods. A new project asks for its dataset, its
units, and whether to start from legal neighborhoods or from one, "Everything".

### Neighborhoods

The rules are the original's:

- **A parcel is in exactly one neighborhood.** They nest to any depth under
  "Everything", which can't be deleted.
- **Lasso** makes a child of the selected neighborhood from the parcels directly in
  it. Others the lasso touches stay where they are.
- **Reassign lasso** moves every parcel it touches into the selected neighborhood.
  If that would empty others, the page names them and asks first.
- **A new child gets a copy** of its parent's table. After that they're separate.
  **Apply to children** copies it again.
- **Deleting** asks which neighborhood gets the parcels, nearest first. Children
  move up to the parent.
- **Buttons do everything the shortcuts do.** The original's lasso needs Shift or
  Ctrl held down, which is easy to miss.

### Land tables

```
land value = rate(units) × (every multiplier that applies) + (every addition that applies)
```

- **One unit per table,** or "lot", which is 1 for every parcel.
- **The rate** is flat, or marginal: a different rate for each part of the
  quantity.
- **Adjustments** multiply or add, for parcels that match all of a list of
  conditions. An addition can be per unit of a field, above a threshold.
- **Editing previews** the new land values and ratio study beside the current
  ones. Nothing changes until **Apply**.
- **A parcel gets no value** if its table or quantity is missing. These are counted.

This is what the draft input sets format can hold, so every table can be exported.

### Sales

- **Which sales count** follows Model Runner: the office's sale codes are marked
  valid, invalid or ignored, the price is above zero, and the sale covers one whole
  parcel. The page shows how many sales each rule removed.
- **Flags:** known good, unflagged or disqualified, on one or many at once.
  Disqualified sales are left out of everything. The other two count equally.
- **Sales of several parcels aren't used,** as in the original and Model Runner.

### Time-adjusted prices

The original expects prices already adjusted to the valuation date. civil-os
datasets hold the prices paid, so the app makes the adjustment, with openavmkit in
a job.

- **Two groups** (*proposed*): vacant and improved sales, which are different
  markets.
- **The page shows each group's price index.** Each can use its own index, the
  other group's, or no adjustment.
- **A warning below 300 sales,** as in Model Runner, where indexes from few sales
  followed noise. Vacant land will often be below it.
- **Changing which sales count** marks the adjustment out of date. Metrics keep
  using the last one, and say so, until it's run again.
- **Metrics always say** which prices they use.

Model Runner adjusts prices too, and could give the same sale a different price. A
price index both apps can use is proposed in civil-os, in its
`docs/sale-price-indexes/intent.md`. The prototype doesn't wait for it.

### Metrics and evidence

Definitions and thresholds come from the calculation module and match the
original's. A figure is "Undefined" only when there are too few sales to calculate
it. Every figure shows how many sales or parcels it used.

### Building costs

The original subtracts a building's depreciated cost from an improved sale's price
to estimate its land value. civil-os doesn't hold these costs yet. It has an
[intent for them](https://github.com/civil-labs/civil-os/blob/main/docs/cost-estimates/intent.md).

- **There's no way to import costs,** and nothing in the page asks for them.
- **Prepared files have an optional cost column.** Once civil-os supplies costs,
  the import fills it, and the features turn on for datasets that have it.
- **Without costs,** improved-sale evidence and allocation ratios are disabled, with
  one short line saying why.
- **They're tested** on synthetic data with costs.
- **The office's existing building values are never used instead.** They may already
  include some of the land's value, which is what these figures are meant to find.

**The effect until then:** only vacant sales and the previous roll say what a rate
should be. Built-up places may have too few vacant sales to go on. The page shows how
many there are beside each ratio study.

## Export

A job writes these from one version of a project:

| File | Holds |
|---|---|
| Neighborhood set | Neighborhoods, each parcel's neighborhood, and the sales used |
| Land table set | Tables, and each parcel's land value |
| `parcels` | One row per parcel, as GeoParquet or CSV, for other tools |

- **The sets follow draft 0.1** of the input sets format, including adjusted prices.
  It may change before 1.0, and the exporter follows it.
- **Every export is checked** by recalculating each land value from the exported
  files, within the format's tolerance. One that doesn't match fails.
- **This tests the format.** A synthetic project exported from here is one of the
  things it needs before 1.0.

## Licensing

- **This repo is MIT.**
- **The original is AGPL-3.0,** copyright John Kossa. Its code isn't copied or
  translated here. Screens, the map and the backend are written new.
- **Calculations come from a separate module,** which its author would make from the
  original's code and license under AGPL-3.0. Only `apps/worker` imports it,
  unchanged and pinned by commit.
- **The Python image** is distributed under AGPL-3.0's terms, with the licenses and
  links to the exact source of the module, openavmkit and the worker. The app's
  footer has the same links and credits the original.
- **A commercial deployment** gets its author's permission first (owner).
- **Not settled:** the module doesn't exist, and this hasn't been agreed with its
  author. A lawyer should confirm the arrangement, since the backend calls this
  service directly and more often than Model Runner's calls its worker.

**What the module needs:**

- functions that take plain arrays and tables, with no Qt, files or sessions;
- land values from a table, the ratio study, uniformity, clustering, evidence,
  allocation ratios, and the change from the previous roll;
- a Python version that openavmkit also runs on. The original needs 3.14, and Model
  Runner runs openavmkit on 3.11. Otherwise the two need separate environments;
- its own tests and versions.

**What can start without it:** the speed test except its metrics, the repo, sign-in,
import, neighborhoods, sales and time adjustment.

## Data and privacy

- **Only synthetic data** goes in this repo, including names of places.
- **Datasets hold no owner names,** and the app doesn't ask for them.
- **Logs** follow Model Runner's rules: no secrets, personal data or property data.
  Lasso outlines count as property data.

## Testing

- **A synthetic county,** adapted from Model Runner's, with a known land price
  pattern, vacant and improved sales, parcels that share a shape, parcels with none,
  and optional costs.
- **Known land values:** the input sets format's worked example gives the same
  numbers here.
- **Neighborhood rules:** every action, then undo and redo, gives back exactly the
  same neighborhoods.
- **The map:** the parcel number in a tile matches the shape at that place, and a
  lasso takes the parcels PostGIS says it touches.
- **Access:** the owner-only rule on every call that changes data, and that the
  calculation service can't be reached from outside.
- **Without WebGL:** the browser test runs with it turned off.
- **Speed:** the [targets](#speed-test) are measured by hand on the office laptop, not
  in CI, whose machines are too uneven.

## Acceptance criteria

1. The success test passes on the demo, and on a real civil-os instance.
2. It passes with WebGL turned off.
3. The speed targets are met at 400,000 parcels, or the owner accepts the misses.
4. A second user can view and duplicate a project. The backend refuses their
   attempts to change the original.
5. After 50 mixed changes, undoing all of them gives the starting project, and
   redoing them gives the final one.
6. An export passes its recalculation check, and its files follow the input sets
   draft.
7. With no costs, nothing asks for them and nothing fails. With synthetic costs, the
   features that need them work.
8. Two tabs editing one project can't overwrite each other.
9. Restarting the calculation service loses no work.
10. The Python image includes the licenses, and links to the source, of its AGPL-3.0
    parts.

## Open questions

1. **Is a price index for vacant land useful with few sales?** The draft lets the user
   choose, and starts with each group's own index. Starting with the improved sales'
   index may be better when there are few vacant ones.
2. **Which office laptop is the reference** for the speed test?
3. **Do offices use virtual desktops?** The draft assumes some do.
4. **Which basemap?** Its provider must offer image tiles and allow this use.
5. **The set ID in an export.** A land table set must name its neighborhood set's
   civil-os ID, but civil-os can't register sets yet. The draft would use an ID the app
   makes. The format's authors should confirm.

## Out of scope

- Uploading files, and opening the original's session files
- Importing building costs
- Registering sets with civil-os, until it can
- Several people editing one project at once
- Compare, proposed levels, fitted curves, the split check and the market check
- AI tools
- Working offline
- Authorization beyond "the owner edits, everyone views"
- Deploying to a cluster, which gets its own spec
