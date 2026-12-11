# Native MOVA NutriPal dashboard

The generator produces either a complete responsive Sections dashboard (up to three columns on wide screens, fewer on small screens) or a single manual Lovelace card. The single card is read-only. The full dashboard allows explicit edits to the existing reference weight and daily target in Technical; no dispensing or acknowledgement controls. No frontend plugin or global theme is required. Entity icons and colors follow the integration and the active HA theme.

## V5.2 dashboard layout (integration v0.2.5-beta.2)

- **Home:** two responsive sections, two compact tiles, an exclusion-aware consumption summary, a scheduled-meal progress summary, next scheduled meal, on-demand camera, health summary and 24-hour bowl graph. The bar represents the scheduled meals reported complete (blue) and remaining (orange), not all dispensed food. The total includes remaining meals. Progress requires a coherent supported daily schedule and online status; inconsistent or unavailable data are not interpreted as completed meals. Reconstructed or total theoretical dispensing is shown separately on representative days. On excluded days raw intake is replaced by a warning on Home, but retained in Technical and History. The configured reference is visible, with a warning if it differs from the physical weighing proposal. No setting is applied automatically.
- **Schedule:** daily program with estimated weights, plus the native calendar if enabled. No historical dispensing is inferred from planned events.
- **History:** up to seven recent archived balances with native colored Markdown bars relative to each day's target, the full 30-day table, and raw 48-hour counter history. Excluded/incomplete days are not plotted as representative balances. Raw counters reset at midnight and may include calibration trials.
- **Technical:** detailed daily balance, simulation, physical reference, diagnostic calibration, device status, maintenance and manual-command status. The native Configuration card exposes the reference weight and daily target if enabled. The midnight diagnostic card shows the last boundary decision and its reasons (beta.2). Other cards are read-only.

The full dashboard uses existing paths (`feeding`, `meals`, `feeding-history`) and adds `technical`. Optional data and disabled entities are not guessed. The single-card format retains the previous detailed layout. No custom frontend, theme, integration update or HA restart is needed for dashboard-only changes.

## Generate locally

After installing the integration and restarting Home Assistant, run from this repository on a computer that can SSH into HA:

```sh
ssh root@HOME_ASSISTANT_IP 'cat /config/.storage/core.entity_registry' | python3 tools/generate_dashboard.py --language fr --format dashboard --title 'MOVA NutriPal' > /tmp/mova-nutripal-dashboard.yaml
cat /tmp/mova-nutripal-dashboard.yaml
```

Replace the SSH destination with your own. For English use `--language en`. For a single card use `--format card` (also the default, for compatibility). The script runs locally and reads registry data from standard input; do not upload or share the registry. It resolves actual entity IDs through the existing unique IDs, including renamed entities. For multiple feeders, pass `--device` with the selected HA device registry ID. Missing or disabled required entities are reported; optional entities, including the camera, are omitted rather than guessed.

The Schedule view is included if the selected feeder has the daily program sensors or an enabled calendar. Calendar events are projections, not dispensing history.

## Install the generated configuration

For a full dashboard, create a **new** empty dashboard in Home Assistant (Settings > Dashboards). Open it, enter edit mode and open the Raw configuration editor from the menu. Paste the generated content, replacing only this new dashboard's configuration, then save. JSON syntax is valid YAML. To preserve an existing dashboard, make a backup or use the single-card format instead: add a Manual card and paste its generated configuration.

The camera tile is present only when the camera entity is enabled in the selected device's registry. It uses the native More info dialog and never embeds a picture or auto-playing live stream. Opening the dialog can start the stream; closing it leaves HA's normal idle timeout in control. Other cards or viewers may still request video or JPEGs. No change to global HLS settings is needed.

The next meal is displayed only for an unambiguous supported daily kibble schedule; unsupported, overdue-unconfirmed or unavailable schedules remain unavailable. The displayed time is a schedule, not a guarantee of dispensing. Estimated distribution and forecast are not measured consumption. Automatic supplementation remains simulation only.

Do not commit generated personal dashboards or registry data to the public repository.

### Daily balance (alpha.4)

Regenerate the dashboard after the new diagnostic sensors are created. The feeding view separates MOVA consumption, reconstructed dispensing, and theoretical estimates (including the reference weight). The optional Feeding history view shows archived dated totals, including incomplete days, with missing quantities displayed as unknown. The first complete day requires both observed midnight boundaries. No historical reconstruction is attempted for days before installation. No dashboard action dispenses food. Reference weight and target can be edited explicitly in Technical (V5.2).

Since alpha.6, the configured reference is authoritative and automatic calibration medians are diagnostic only. The optional physical weighing proposal is displayed separately from the active reference. Regenerate after updating.

### Beta dashboard

The main view prioritizes the current daily schedule and the configured physical
reference. If a reconstructed balance is unavailable, the main colored summary still shows
scheduled progress when the plan is coherent. A marked day displays a non-representative
warning on Home; unmodified raw counters remain in Technical and History. The
history view labels excluded rows; the physical card displays the latest recorded
weighing series and whether its proposed value matches the configured reference.
The three-sample diagnostic progress is no longer the main calibration card when
the physical reference entity is present. No custom Lovelace cards are required.

## Pet health (v0.2.6-alpha.2)

A fifth **Health** view is generated when the selected feeder has an enabled
`pet_health` sensor. By default it uses a native read-only Markdown summary of
all profiles, so the generator continues to work without any frontend resource.

For interactive dated weight charts, entry of direct or carrier-based weights,
profile editing and explicit correction of previous measurements, install the
optional self-contained local card. It reads the profile and weight sensor
attributes in the HA frontend and uses the existing validated health actions.
It has no external assets, cloud requests or feeding controls. New pets are
shown without regenerating the dashboard. Imported dates are plotted from the
local history, not from HA Recorder timestamps.

1. Copy `dashboard/mova-pet-health-card.js` to
   `/config/www/mova-pet-health-card.js` on the HA host, e.g.:

   ```sh
   ssh root@HOME_ASSISTANT_IP 'mkdir -p /config/www && cat > /config/www/mova-pet-health-card.js' < dashboard/mova-pet-health-card.js
   ```

2. In HA, enable Advanced Mode in your user profile if needed. Open Settings >
   Dashboards > Resources (the three-dot menu), add `/local/mova-pet-health-card.js?v=1`
   as a **JavaScript module**. With YAML-managed resources add the equivalent
   `url` and `type: module` to your existing `lovelace.resources` configuration
   instead. If creating `www` for the first time, a Core restart may be needed
   before `/local` is served. Reload the browser after adding the resource.
3. Generate the full dashboard as usual, adding `--health-ui` to the generator
   command. Without that flag the native read-only summary is used instead.
4. Import or create profiles using the existing health actions. Historical
   measurements are read from the individual weight sensors. Do not disable
   those sensors if you want the historical chart and correction selector.
   Profile edits and measurements are saved by the backend, not in the browser.

The local card and generated configuration are generic. Keep any private import
script outside the repository; no personal names or measurements belong in Git.
A correction requires both an explicit checkbox and confirmation. One weight per
pet/date remains the rule. Empty optional profile fields preserve existing values;
clearing targets, deleting profiles or removing weights is not supported yet.
There are no veterinary records or food profiles in alpha.2. A real HA validation
is required; the optional offline browser smoke test uses a mocked HA frontend:

```sh
python tools/test_pet_health_card.py /usr/bin/chromium
```

This optional test requires Playwright and Chromium; neither is required by the
integration or the regular Python unit tests.

## Food profiles (v0.2.6-alpha.3)

The optional Health card now includes a shared food profile, mixture components,
optional declared calories, dated history and an add/correct form. Weight graphs
show vertical markers for food period start dates within their displayed date
range. The native read-only Health view also shows the current declared mixture.
The card never changes live feeding settings or recommends a ration. Update the
local `mova-pet-health-card.js` resource and increment the resource query string
(e.g. `?v=2`) to avoid using the cached alpha.2 JavaScript. Use `--health-ui` when
generating the dashboard to enable the interactive card. The native fallback can
be used without the resource. Existing pet history is retained.

## Care log (v0.2.6-alpha.4)

The interactive card adds a care log per pet, for completed visits, vaccinations,
parasite control, deworming, treatments and observations. Enter the actual event
date, a title and optional notes. A follow-up date is optional and is specified
by the user or veterinarian, never calculated from a treatment name. Open
follow-ups are sorted by due date, with overdue/today/upcoming indicators. To
mark a follow-up done or correct an event, select the existing record and
explicitly confirm its replacement. Identical new records are ignored; different
records on the same date are allowed. No push notification, recurring schedule,
medical recommendation, attachment, or deletion is provided by this release.
The read-only native view shows the recorded event count.

After upgrading the integration, replace the local card file and bump the
resource URL to `/local/mova-pet-health-card.js?v=3`, then reload the browser.
Existing profiles, weights and food periods are migrated without changes.
Back up HA before upgrading; downgrading after the new storage is written
requires restoring the pre-upgrade health file (older releases reject unknown
storage fields). The log is local but is visible to HA users with access to the
health sensor. History attributes are excluded from normal Recorder history.

## Health readability and optional reminders (v0.2.6-alpha.5)

The interactive card uses a shared time range and weight scale for all pets,
separate colours, real time ticks, localized dates, the age of the latest
measurement, and a compact food mixture bar. The common period can be set to
baseline, 3/6/12 months or all history. A pet with no measurements in that
period is shown as such, rather than silently displaying older measurements.
The declared food start date is not automatically inferred or corrected.

Replace the local card file and update the existing module resource URL to
`/local/mova-pet-health-card.js?v=4` after upgrading. No dashboard regeneration
or data re-import is required for an existing interactive Health view.

### Optional daily health notification

`dashboard/health_reminders_automation.yaml` is an example native Home Assistant
automation, in French. Create a new automation, open its YAML editor, and paste
the file. Replace `sensor.example_pet_health` with the actual global Pet health
tracking sensor of your feeder (not an individual weight sensor). Adjust the
09:00 local time, weighing interval (7 days is an example; 0 disables weight
reminders) and care lead time (7 days is an example; 0 means due/overdue only).
It evaluates dates against HA's local date and uses only the selected health
sensor. A completed follow-up, a record with no due date, or an unavailable
sensor cannot generate a new reminder. It sends one grouped persistent HA
notification per scheduled run while reminders remain outstanding; its stable
ID replaces the previous notification and it is dismissed on the next
successful run with nothing due. No schedule is invented from a care category.

For optional Companion App push notifications, add the commented notify action
in the nonempty-message sequence and select your actual `notify.mobile_app_*`
action. This sends the same health message to the selected destination, daily
while outstanding. Configure it only if you want to share that information with
the chosen notification service. Nothing is enabled automatically; saving the
automation opts in. The daily time trigger does not catch up missed runs when
HA is offline. The example is not a medication scheduler.

Unit tests render the actual YAML templates with Jinja2 and PyYAML; install
`python -m pip install -r requirements-dev.txt` before running the suite.
Actual HA automation execution and mobile delivery require validation on HA.
No storage format changes were made relative to alpha.4.


## Health stabilization (v0.2.6-beta.1)

Upgrade from alpha.5 through HACS, restart Core, copy the matching local card
and change the existing module resource URL to `/local/mova-pet-health-card.js?v=5`.
Reload the browser. No dashboard regeneration, re-import or reminder automation
change is needed. Keep backups of the existing local health file and HA config.
Existing measurement and food-period dates are fixed when editing a record;
corrections update its content, not its identity. Open weight, food and care
history sections remain expanded during normal state refreshes. If a storage
write is interrupted, health writes are disabled until reload; wait for the
write to settle and verify the saved record after reload before retrying.

## Pet identity and care renewal (v0.2.6-beta.2)

Upgrade from beta.1:

1. Create a Home Assistant backup including the local health store
   (`.storage/mova_nutripal.<entry_id>.pet_health.json`), configuration and `www`.
   Keep a copy outside HA. Do not remove the existing integration.
2. In HACS select the matching beta.2 release, download it and restart Core.
3. From the matching source checkout, copy the local card (replace the SSH destination):

   ```sh
   ssh root@HOME_ASSISTANT_IP 'mkdir -p /config/www && cat > /config/www/mova-pet-health-card.js' < dashboard/mova-pet-health-card.js
   ```

4. Edit the existing JavaScript module resource URL to
   `/local/mova-pet-health-card.js?v=7`, then reload the browser. Do not create a
   second resource. No regeneration, re-import or reminder automation change is needed.
5. Verify existing profiles, weights, food history and care records before editing.
   Configure photos and colours using [the visual identity guide](PET_HEALTH_VISUALS.md).
   See [the renewal guide](PET_HEALTH_RENEWAL.md) for the New care button.
   Cancel a renewal to test the form without creating a fictional medical event.
   Verify reminders in HA and observe the next actual scheduled meal and midnight boundary.

Photos are optional, stored under `/config/www/pets/`, and may be accessible
without authentication. Never commit personal photos or private HA data.
If downgrading after saving a visual field, restore a compatible health backup
and the matching older card/resource; doing so can discard newer health edits.
Do not delete the health store to work around an upgrade problem.

Offline development checks (not a substitute for real HA validation):

```sh
python3 -m pip install -r requirements-dev.txt
python3 -m unittest discover -s tests -v
node --check dashboard/mova-pet-health-card.js
python3 -m pip install playwright
python3 -m playwright install chromium
python3 tools/test_pet_health_card.py
python3 tools/test_pet_health_visuals.py
```

The Playwright checks run headlessly with its bundled Chromium. Install browser
system dependencies if requested by Playwright. No real feeder calls are made.

## Health ergonomics (0.2.6-beta.3)

The **Add a measurement** button opens the existing weighing form with the
selected pet and today's date. It never saves a measurement on its own.
An existing weighing draft must be explicitly discarded before starting a new
one. The measurement method remains selected; the source defaults to Home.
The age indicator highlights missing or old weighings. Configure the optional
`weighing_warning_days` integer in the existing custom card YAML (default 7,
0 disables the warning, maximum 365). This is a display setting only and does
not change the reminder automation or recommend a weighing interval.

```yaml
type: custom:mova-pet-health-card
entity: sensor.example_pet_health
language: fr
weighing_warning_days: 7
```

Follow-up dates now display a relative day count in HA's timezone. No new date
is calculated or saved. Avatars are larger and up to three upcoming care items
are shown without an internal scrollbar. Longer lists remain scrollable.
No data migration or changes to feeding, calibration or cloud logic are needed.

### Upgrade from beta.2

1. Back up Home Assistant, including the local health store, dashboard config
   and `www` directory. Do not remove the integration or the pet photos.
2. Download beta.3 from HACS and restart Home Assistant Core.
3. Replace only the existing card file with the matching release file:

   ```sh
   curl -fL https://raw.githubusercontent.com/GuillaumeBerland/ha-mova-nutripal/v0.2.6-beta.3/dashboard/mova-pet-health-card.js -o /config/www/mova-pet-health-card.js.new && mv /config/www/mova-pet-health-card.js.new /config/www/mova-pet-health-card.js
   ```

4. Edit the existing JavaScript module resource to
   `/local/mova-pet-health-card.js?v=8` and reload the browser. Do not add a
   duplicate resource or regenerate the dashboard.
5. Verify the retained photos and histories, quick weighing selection for each
   pet, the age warning, care date labels and mobile layout. Do not enter fake
   care events or weights into real health records just to test the interface.

The card setting is optional; no YAML edit is needed to use the default.
The optional reminder automation is unchanged. If rolling back to beta.2,
restore its matching JavaScript file and resource URL (use a fresh cache-busting
query if needed); no health data rollback is required solely for this release.
Continue real HA validation, including actual reminders, scheduled meals and
the midnight boundary, before promoting to stable.

## Stable health release (v0.2.6)

Version 0.2.6 has the same runtime code and health storage as beta.3.

1. Back up Home Assistant, including the health store, dashboard and `www` files.
2. Install `v0.2.6` through HACS and restart Home Assistant Core. Do not remove
   the existing config entry, health store or pet photos.
3. If upgrading from beta.3 with its matching card installed, keep the existing
   `/local/mova-pet-health-card.js?v=8` resource. No JavaScript update is required.
   For earlier releases, copy the stable card using the command below and edit
   the existing resource URL to `?v=8` (or a fresh query if necessary).

   ```sh
   mkdir -p /config/www
   curl -fL https://raw.githubusercontent.com/GuillaumeBerland/ha-mova-nutripal/v0.2.6/dashboard/mova-pet-health-card.js -o /config/www/mova-pet-health-card.js.new && mv /config/www/mova-pet-health-card.js.new /config/www/mova-pet-health-card.js
   ```

4. Reload the browser if the resource changed. Verify the retained histories,
   photos, care follow-ups and normal scheduled feeding.

No dashboard regeneration, data re-import or reminder automation changes are
required. Rolling back to beta.3 requires no storage migration solely because
of this release; retain a backup and use the matching card. The feeder remains
cloud-connected. The native read-only health summary is still available.
