# MOVA NutriPal for Home Assistant

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="custom_components/mova_nutripal/brand/dark_logo@2x.png">
  <img src="custom_components/mova_nutripal/brand/logo@2x.png" alt="MOVA NutriPal — community integration" width="380">
</picture>

**Unofficial community integration — stable release 0.2.6.** Tested device model: `mova.feeder.q2503` (NutriPal 10 Ultra). EU MOVA cloud; currently uses Europe/Paris for feeding dates. The 0.2.6 release promotes beta.3 after stable daily use reported by the maintainer. Experimental feeding diagnostics and manual controls still require individual validation; wider compatibility is not established. No affiliation with MOVA or Dreame.

## Features
- Daily consumption, food bowl weight, dispensing count, desiccant lifetime and device status.
- Local pet profiles, dated weights, shared food history, individual care records, optional photos and health reminders.
- Hybrid feeding simulation that reserves the remaining autonomous schedule.
- Passive calibration around scheduled meals, with a median of recent accepted measurements.
- Optional manual one-portion supplement, disabled by default, with persistent lock on uncertain results.
- Automatic supplementation remains **simulation only**. No schedule changes are sent.

Keep an adequate independent feeding plan, verify that scheduled feeding works without internet, and monitor pets directly. Do not rely on this software as the sole food supply. Total distributed weight is an estimate; intake and distribution are different metrics. The configurable 100 g is not nutrition advice.

## Installation (HACS)
After a GitHub release is published, open HACS > Custom repositories and add `https://github.com/GuillaumeBerland/ha-mova-nutripal` as an Integration. Download a release, restart Home Assistant and add MOVA NutriPal in Settings > Devices & services. Existing users: back up HA, update the existing component and restart; do not remove the config entry or stored calibration. Keep manual dispensing disabled until verified. Do not bypass a command lock without checking the feeder physically.

## Scheduled meal calendar
The native read-only calendar projects the current supported daily kibble schedule for today and the following 59 days. No additional cloud calls, no schedule writes, and no historical reconstruction. Unsupported repeat types, expired or invalid schedules are unavailable rather than guessed. Ambiguous or nonexistent local times during daylight-saving transitions are omitted. Events are one-minute calendar markers, not confirmed dispensing or measured durations. Use the calendar for information, not feeding automation.

## Dashboard
A native dashboard is available in a responsive Sections layout or as a single card. See [dashboard instructions](dashboard/README.md) to generate it with your actual entity IDs (French or English). The optional camera opens on demand; no extra frontend plugin or global theme is required.

## Development
Before the first publication, run `bash prepare.sh` using the existing local upstream clone (optionally supply its path). It exports the three pinned transport files and the original license. They must be committed; HACS users do not run the script. Run `python3 -m unittest discover -s tests -v`. Tests do not connect to MOVA or dispense food. HACS and live HA validation remain separate checks.

Report issues without tokens, passwords, device identifiers, camera URLs or private logs. See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) and [CHANGELOG.md](CHANGELOG.md).

## Français
Intégration communautaire non officielle pour la NutriPal 10 Ultra (version stable 0.2.6). Le suivi de santé est local ; la communication avec le distributeur dépend toujours du cloud MOVA. Le mode hybride automatique reste en simulation. La calibration passive et le complément manuel doivent être validés dans HA avant utilisation. Conserver le programme autonome adapté aux animaux. Installation via un dépôt personnalisé HACS après publication d'une release ; redémarrer HA sans supprimer l'intégration existante. Le code Dreame et sa licence sont intégrés avant la première publication.

## Assisted calibration

Keep automatic supplementation in simulation and manual dispensing disabled. In Developer Tools > Actions, select `mova_nutripal.add_calibration_measurement` and target only the **Valid calibration samples** sensor. Enter the actual number of portions, the local MOVA date, the cumulative daily portion counter immediately after the measured distribution, and the kibble-only weight before/after (same tare). Confirm no food was eaten, added or removed between weighings. No food is dispensed by this action. The action saves locally, then requests one normal coordinator refresh.

Example: 5 portions, 0 g before and 34 g after, daily counter 12, on 2026-11-24 gives 6.8 g per portion. Do not enter the example for a different event. Samples must be 2–20 g per portion, and dates must be within the last 30 days. Overlapping portion-counter ranges on the same day are rejected among the 15 retained samples, across assisted and passive sources. Older legacy samples are preserved but have no event identity. Only record a weighing once; do not reuse an evicted measurement. The last 15 accepted samples share one unweighted diagnostic median, available after three valid samples; it never replaces the configured reference. Reset calibration removes both kinds of samples. The existing reference weight is not changed automatically. The calibration samples sensor exposes the retained sample details and source counts.

### Experimental compensated calibration (diagnostics only)

When passive calibration is enabled and manual supplementation is disabled, the integration can observe a supported autonomous meal. The estimate is `(bowl_after - bowl_before + intake_after - intake_before) / portions`. Since alpha.5, it requires two coherent pre-meal readings, early post-meal coverage, a completed schedule and a matching portions counter. It tracks the largest observed bowl weight and waits at least 25 minutes after the scheduled time with at least five minutes of consistent mass balance (1 g tolerance). It can wait up to 30 minutes for delayed intake counters. Estimates below the observed increase in bowl weight by more than 1 g are rejected. Missing readings, changed schedules and counter resets can invalidate the observation entirely. Observations are not certified measurements: the cloud readings may be delayed or consistently incorrect, a peak may be missed, food may be moved, and a manual action in MOVAhome cannot always be detected.

The diagnostic sensors `compensated_samples` and `compensated_weight` expose a count and median of accepted version-2 observations among the last 30 retained records. The count sensor includes `observations`, `observation_status`, `legacy_observations` and `rejected_observations` attributes. Older observations are retained as `legacy_unverified` and excluded from the count and median; completed rejected observations are also retained but excluded. Interrupted observations may only update the status without creating a record. The experimental median is never used for the hybrid planner or manual dispensing guards. Disabling passive calibration pauses collection; resetting the normal calibration does not delete these diagnostic observations. The existing 30-second near-meal polling is unchanged; when compensated observation remains active, polling continues at 60 seconds until the end of its extended window, then returns to normal. This increases the number of cloud snapshots during that window but adds no new API endpoints or feeding commands.

### Experimental daily feeding balance (alpha.4)

The daily balance is diagnostic only: consumed grams plus current bowl weight minus the inferred midnight bowl weight. The cloud consumption and bowl readings are not independent measurements. Manual food additions/removals and delayed counters may distort the reconstruction. A day boundary is inferred only from matching valid readings within six minutes on either side of local midnight (Europe/Paris), unchanged bowl weight, zero current-day counters and matching previous-day counters. Missing boundaries remain unknown; no retroactive history is fabricated. Thirty days of dated completed/partial balances are stored separately from the actuator safety state; theoretical weight uses the reference at the last valid reading of that day. The corrected forecast uses reconstructed mass plus the existing estimated remaining meals, never feeding decisions. Beta.2 uses the same snapshot endpoints but polls every minute around midnight (23:50–00:15, unless an existing faster interval applies). If the original observations match except for delayed previous-day totals, it can retry until 00:15, provided subsequent observations retain zero daily counters and unchanged bowl weight. It records the most recent boundary decision and rejection reasons. Other failures are not reconstructed. The dashboard generator optionally adds a feeding history view and prioritizes the reconstructed balance when available.

## Physical weighing reference (alpha.6)

The configured portion weight is the sole reference used for estimates, simulation and manual command guards. Existing configured values are preserved (including the previous 9 g default); adjust the reference explicitly after weighing. Automatic calibration still collects diagnostics when enabled but no median overrides this setting. To record a physical weighing series, use `mova_nutripal.record_physical_calibration`, targeting the existing valid calibration samples sensor. Supply `measurement_date`, `trials` (3–30 objects with `portions` and `grams`, net kibble weight), and `confirmed: true`. Keep manual supplementation disabled and confirm animals could not eat during weighing. Up to ten series are stored; identical retained series are rejected. The suggested reference is the total grams divided by total portions rounded to 0.1 g. The new suggested physical reference sensor exposes the series and whether the latest proposal matches the configured reference. To apply a proposal, explicitly set the existing portion reference number or integration option. Recording alone never changes settings or dispenses food; it requests a normal refresh. Resetting the classical calibration does not erase physical series. Existing measurements and daily history are preserved.

### Representative feeding days (0.2.5-beta.1)

The configured reference remains the only feeding reference; automatic calibration
is diagnostic only. The normal daily program is a separate estimate calculated
from the currently supported daily schedule and configured grams per portion. It
is not an actual dispensing measurement, and excludes extra/manual test portions.

Physical weighing series automatically flag their dates within the 30-day history
window as non-representative (even for an existing series after upgrading). To
flag another day, use the `mova_nutripal.mark_feeding_day` action targeting the
feeding history count sensor (`daily_history_count`). Supply `measurement_date`
(local MOVA date, within 30 days) and `reason` (1–120 characters). This does not
reset or correct MOVA counters, change the feeding plan or trigger dispensing.
Raw observations remain available; marked days have no published representative
reconstruction or corrected forecast. Archived rows retain their raw values and
carry an `excluded_reason` attribute; consumers must filter these rows before
calculating statistics. No retroactive history is invented. Marks expire with
the 30-day history window; there is not yet an unmark action.

The beta still requires real-world validation of the midnight boundary, diagnostic
history and camera behavior. Automatic supplementation remains simulation only.

## Local pet health tracking (0.2.6-alpha.1)

This opt-in local feature adds a **Pet health tracking** sensor (profile count) and an independent weight sensor for every registered pet. It does not query MOVA, identify pets using the camera, estimate individual food intake, change food portions or provide veterinary advice. A feeder entry must be set up successfully before the health entities are loaded; once loaded they do not depend on the feeder's current cloud availability. No pets or weights are supplied by default.

In Developer Tools > Actions, select exactly one **Pet health tracking** sensor for both actions (not a feeder consumption sensor or individual pet weight sensor):

- `mova_nutripal.save_pet_profile`: `pet_id` (stable lowercase letters, digits and underscores, 1–32 characters), `name`, optional `target_kg`, optional ISO `baseline_date`. Target and baseline are user-defined; set the target with your veterinarian. The baseline defaults to the earliest recorded weighing when no date is explicitly set. Reusing an ID updates the profile and preserves its measurements; omitted optional settings remain unchanged. The pet name is also in sensor attributes; entity/device registry display names can be customized in HA.
- `mova_nutripal.record_pet_weights`: `pet_id`, `measurements` (a list of objects), optional `replace_existing: false`. Each object contains `date`, `source` (`home`, `veterinarian`, or `other`) and exactly one of `weight_kg` (direct) or `gross_kg` plus `cage_kg` (net = gross minus cage). Use decimal kg to at most three places. Dates use the configured Home Assistant timezone for future-date validation. Import multiple historical rows at once; they are sorted by measurement date, not upload date. Identical imports are idempotent; a different measurement on the same date is rejected unless replacement is explicitly allowed. An invalid row rejects the whole batch.

Example action data (fictional):

```yaml
pet_id: cat_a
measurements:
  - {date: '2025-01-01', source: veterinarian, weight_kg: 4.5}
  - {date: '2025-02-01', source: home, gross_kg: 5.35, cage_kg: 1.0}
```

Weight sensors expose the latest dated net weight in kg, target, baseline, signed change in grams/percent, difference to target, and the dated `measurements` attribute with weights in integer grams. Imported dates are not backdated in HA Recorder; the future Health dashboard will use the stored dates. The full measurements attribute is excluded from Recorder to avoid growing its database with repeated copies. The local versioned JSON file is `.storage/mova_nutripal.<entry_id>.pet_health.json`, independent of feeding/calibration data. Back it up; do not publish it or personal import files. Invalid or failed storage disables health writes rather than silently overwriting history. Data is retained on entry removal; no profile deletion or target clearing UI/action yet. Limit: 20 profiles, 1000 dated weights per profile, one measurement per date; limits reject new data rather than delete older measurements. The native Health dashboard, medical event tracking and food profiles are planned for subsequent versions. This feature is experimental until tested in HA 2026.11.2.

### Health dashboard (v0.2.6-alpha.2)

The dashboard generator includes a native Health summary when the pet health
sensor is enabled. An optional bundled local Lovelace card adds dated weight
charts (including imported measurements), target progress, profile management,
and direct/carrier weighing and explicit historical corrections. See
[dashboard installation and health card setup](dashboard/README.md#pet-health-v026-alpha2).
No change to feeding decisions or cloud polling is made.

### Food profiles (v0.2.6-alpha.3)

The Health view now supports local, dated food periods shared by all animals on
one feeder. Record the mixture name, component shares by mass (total 100%),
optional energy densities in kcal/100 g, declared daily target ration and declared
physical portion reference. The latest period applies from its start date until
the next recorded period. Record each actual mixture during a transition; do not
create a future period or infer the date of an unobserved past change.

Use the Health card or `mova_nutripal.record_food_period`, targeting exactly one
Pet health tracking sensor. Example (illustrative, not a dietary recommendation):

```yaml
action: mova_nutripal.record_food_period
target:
  entity_id: sensor.example_pet_health
data:
  period:
    start_date: "2026-11-26"
    name: Example mixture
    components:
      - name: Food A
        percent: 70
      - name: Food B
        percent: 30
    ration_g: 100
    portion_g: 6.8
  replace_existing: false
```

The ration and portion reference are historical declarations, not live feeder
settings. No changes are made to food dispensing, target weights or calibration.
Calories are calculated only if all components have known energy density; ration
energy is an estimate, not actual intake. Profiles are shared, not per-pet
consumption records. The dates appear as markers on weight graphs when inside
the displayed measurement interval. A maximum of 365 periods and 10 components
per period is supported; identical imports are idempotent, and explicit
replacement is required for corrections. Existing weight records migrate on
first save. Back up the health JSON before downgrading to alpha.2, which does not
understand the new `food_periods` field. No history is automatically deleted.

### Local care log (v0.2.6-alpha.4)

The optional health dashboard supports individual care records and manually
specified follow-up dates. No reminder notifications or automatic care schedules
are created. Up to 500 records per feeder are retained; reaching the limit
rejects further additions rather than deleting data. See [dashboard setup](dashboard/README.md).

The `mova_nutripal.record_pet_care` action targets exactly one pet health sensor.
Example (generic pet ID, illustrative dates only):

```yaml
action: mova_nutripal.record_pet_care
target:
  entity_id: sensor.example_pet_health
data:
  record:
    pet_id: example_cat
    date: '2026-11-20'
    category: consultation
    title: Routine visit
    notes: Follow-up date supplied by veterinarian
    due_date: '2026-12-20'
```

A correction requires the existing `record_id` and `replace_existing: true`.
Set `completed: true` with a due date to mark a recorded follow-up done.
Records never modify feeding settings, medications or veterinary schedules.

### Health dashboard improvements and optional reminders (v0.2.6-alpha.5)

The interactive Health card uses a common chart scale and time range, localized
measurement dates, distinct pet colours and a compact food mixture display.
An optional native daily automation can notify about stale weighing dates and
user-declared care follow-ups. Configure the interval, lead time and delivery
destination yourself; no notifications or care schedules are automatically
created. The example and setup instructions are in [dashboard/README.md](dashboard/README.md).
The health storage schema and feeder logic are unchanged. Update the existing
local card resource to `?v=4`. For local unit tests, install the development-only
requirements with `python -m pip install -r requirements-dev.txt`.


### Health stabilization (v0.2.6-beta.1)

This beta consolidates the alpha.5 health features without adding feeding
controls or changing the health storage format. It protects against interrupted
writes and accidental date changes during measurement or food-period correction.
See [dashboard upgrade instructions](dashboard/README.md#health-stabilization-v026-beta1).
The optional reminders are unchanged. Back up HA before updating and verify
actual operation in HA, including the midnight feeding boundary. The tests
are offline and do not establish the accuracy of MOVA's measurements.

### Pet identity and care renewal (v0.2.6-beta.2)

The interactive Health card supports optional local pet photos and custom
colours, a fallback cat icon, compact care entries and atomic follow-up renewal.
See the [beta.2 upgrade instructions](dashboard/README.md#pet-identity-and-care-renewal-v026-beta2),
[visual identity](dashboard/PET_HEALTH_VISUALS.md) and
[care renewal](dashboard/PET_HEALTH_RENEWAL.md) guides.
Existing health data is retained; back up before upgrading. A downgrade to
beta.1 after saving visual fields requires restoring a compatible health file.
The feeder, calibration, cloud polling and optional reminder automation are
unchanged. Validate the release on real HA before considering it stable.

### Health ergonomics (v0.2.6-beta.3)

The interactive Health card adds quick weighing entry per pet, a configurable
measurement-age warning, relative care follow-up dates, larger avatars and an
improved upcoming-care list. See the [beta.3 setup and upgrade instructions](dashboard/README.md#health-ergonomics-026-beta3).
The warning is a visual setting, not a medical recommendation or a change to
notification scheduling. Existing profiles, photos, weights, food periods and
care records are retained. No backend behavior or storage format changes.
Update the local card resource to `?v=8` using the matching release file.

### Stable health release (v0.2.6)

Version 0.2.6 promotes beta.3 without runtime changes. The health store, photos,
profiles, weight and food histories, care records and reminder automation are
unchanged. Back up HA and upgrade through HACS without removing the integration.
See the [stable upgrade instructions](dashboard/README.md#stable-health-release-v026).
An existing beta.3 interactive card can retain its current file and `?v=8` URL.
Earlier releases should install the matching 0.2.6 card file and update the URL.
Feeder communication still requires the MOVA cloud; cloud-free provisioning and
control are outside the scope of this release. Automatic supplementation remains
simulation only. Keep the autonomous feeding plan and validate device-specific
behavior, especially after updating HA or feeder firmware.
