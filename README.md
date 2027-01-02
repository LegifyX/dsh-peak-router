# dsh-peak-router

A provider-agnostic peak/off-peak route rule for DeepSeek Harness.

During a configured pricing window it moves live sessions to one provider/model
pair; outside the window it moves them back to another. Both sides are ordinary
`provider` / `model` ids from whatever the profile declares, so the plugin is
not tied to DeepSeek, deeprelay, or any other platform.

The switch is written with `agent.model.select()`, so each change is a durable
`model/selection` event in the session log — auditable, and never a mutation of
a request already in flight.

A browser half adds a **Peak Router** page under Settings → Web Extensions. The
page edits the same settings the profile patch declares, with the profile kept
as defaults and the page's saves stored as overrides in
`<dsh home>/dsh-peak-router.json`.

## Why

Some providers charge peak prices for part of the day. A flat-rate plan
elsewhere makes those hours the cheapest time to spend that quota instead. The
router applies that choice automatically at the boundary, and can stop when the
target's own subscription meter is nearly spent.

## Configuration

Every field has a default; only the ones you want to change need to appear.

| Field | Default | Meaning |
|---|---|---|
| `enabled` | `true` | Master switch. Live-editable from the row's settings form. |
| `peakRoutes` | `[{ provider: deeprelay, model: deeprelay/deepseek-v4.1-flash }]` | Ordered preference list. The first route with more than the allowance left is used; a route at its allowance falls through to the next. At peak the list is tried before the main route. Off-peak, with `swapBack` on, it is the fallback after the main route. Empty = the main route all day. |
| `peakProvider` / `peakModel` / `peakReasoningEffort` | `deeprelay` / `deeprelay/deepseek-v4.1-flash` / `''` | Legacy single-route fields. Used only when `peakRoutes` is absent or empty. |
| `offPeakProvider` | `deepseek-account` | Provider route used outside the window. |
| `offPeakModel` | `deepseek-flash` | Model used outside the window. |
| `offPeakReasoningEffort` | `''` | Optional adapter reasoning effort. |
| `swapBack` | `true` | Move sessions back when the window ends. `false` = one-way. |
| `respectManualSelection` | `true` | Once you pick a different model in a session, that session is left alone until restart. |
| `timeZone` | `Asia/Shanghai` | IANA zone the window and holiday dates are read in. |
| `peakWindows` | `['09:00-12:00', '14:00-18:00']` | `HH:MM-HH:MM` windows. Multiple windows allowed; `22:00-02:00` crosses midnight. |
| `peakDays` | `weekdays` | `weekdays` (Mon–Fri) or `all`. |
| `holidays` | `[]` | Extra off-peak dates (`YYYY-MM-DD`) in `timeZone`. |
| `quotaAdapter` | `auto` | Usage guard. `auto` checks every route that has a fresh usage reading. `none` disables the guard. The legacy value `deeprelay` maps to `auto`. |
| `quotaProvider` | `deeprelay` | Deprecated and unused: the guard reads each route's own provider. |
| `quotaApiKeyEnv` | `DEEPRELAY_API_KEY` | Credential reference for the built-in deeprelay meter read. |
| `quotaBaseURL` | `https://api.deeprelay.ai` | API origin for the built-in deeprelay meter read. |
| `minRemainingPercent` | `1` | Allowance in percent: the share of each quota kept in reserve. A route is skipped when its tightest window has this much left or less. |

### Examples

DeepSeek peak → deeprelay flat plan (the shipped default):

```yaml
- id: dsh-peak-router
  name: dsh-peak-router
  config:
    peakProvider: deeprelay
    peakModel: deeprelay/deepseek-v4.1-flash
    offPeakProvider: deepseek-account
    offPeakModel: deepseek-flash
```

Several peak routes in preference order — deeprelay first, then a second
provider, then a third; the main route is the final fallback:

```yaml
- id: dsh-peak-router
  name: dsh-peak-router
  config:
    offPeakProvider: deepseek-account
    offPeakModel: deepseek-flash
    peakRoutes:
      - provider: deeprelay
        model: deeprelay/deepseek-v4.1-flash
      - provider: openrouter
        model: anthropic/claude-x
      - provider: zai
        model: glm-4.6
```

A completely different pair — peak to OpenRouter, off-peak to a local model:

```yaml
- id: dsh-peak-router
  name: dsh-peak-router
  config:
    peakProvider: openrouter
    peakModel: anthropic/claude-x
    offPeakProvider: llamacpp
    offPeakModel: Qwen2.5-Coder-7B-Instruct-Q5_K_M
    quotaAdapter: none
```

A provider whose peak window is UTC-based, every day, and needs no meter check:

```yaml
- id: dsh-peak-router
  name: dsh-peak-router
  config:
    timeZone: UTC
    peakWindows: ['01:00-04:00', '06:00-10:00']
    peakDays: all
    quotaAdapter: none
```

One-way (switch at peak, never switch back):

```yaml
    swapBack: false
```

Paused:

```yaml
    enabled: false
```

## Configure in the Web UI

Open **Settings → Web Extensions → Peak Router**. If the Web Extensions parent is
not installed or is disabled, the same page appears as a first-level **Peak
Router** settings section instead. The page shows the current
period, the next boundary, the live route count and the last switch, and edits:

- the enable switch (a pill toggle like the other Web Extensions pages), the
  main (off-peak) route first, then the ordered peak list, and the two
  behaviour toggles;
- a **Thinking level** select for the main route and for each peak route
  (`Adapter default` sends no level). The choices are the thinking levels the
  selected model reports through the LLM registry, for every provider and
  model; no provider, model, or level name is built in. A provider whose
  adapter reports no reasoning metadata offers only `Adapter default`. A
  saved level is kept when the catalog cannot report that model's levels, and
  is cleared when a new model does not offer it. The model list is cached per
  provider for five minutes and cleared when the registry announces a catalog
  change;
- the peak list is editable: **+ Add route** appends a row on a provider that
  is not in the list yet (and reports models), **−** removes a row, and
  **↑ / ↓** reorder it. With no peak rows the main route is used all day;
- under *Schedule, quota and advanced settings*: time zone, days, windows,
  holiday dates, the usage guard, the allowance percent, the deeprelay
  credential reference and API origin.

**Save** writes the overrides and applies them immediately (no restart).
**Reset to profile defaults** deletes the override file. A provider or model
that is already persisted but missing from the catalog still appears in its
select, so an older route is never silently dropped.

## Behaviour

1. **The candidate list** follows the period. Inside a peak window it is
   `peakRoutes` in order, then the main (off-peak) route. Off-peak, with
   `swapBack` on, it is the main route, then `peakRoutes` in order. With
   `swapBack: false` the router does nothing off-peak, as before.
2. **The first available candidate wins.** A candidate is available when its
   tightest usage window has more than `minRemainingPercent` left. The reading
   comes from the dsh-usage snapshot (`provider-snapshots.json`, accepted while
   its `updatedAt` is at most 15 minutes old). That covers percentage plans
   such as OpenKodo (5h, 7d, month) and the deeprelay token meters. Without a
   fresh snapshot, the built-in deeprelay adapter reads
   `/v1/billing/subscription`. A failed read is logged and the route is
   treated as available. A provider with no reading is treated as available.
   When every candidate is at its allowance, the first candidate is kept.
3. **The guard re-checks every minute.** A route that was skipped comes back
   as soon as its window resets or its allowance drops.
4. **Each live agent** on a managed route is moved with
   `agent.model.select()`. A new agent is routed synchronously as it is created,
   so its first step already runs on the right side. A route with a thinking
   level also applies that level when the session already uses the route's
   model. With `respectManualSelection` on, the router leaves alone a level the
   reader changed in the session after the router applied it, and applies a
   new level chosen in the router settings.
5. **Manual choices win.** If you change a session's model after the router set
   it, that session is never touched again for the rest of the process. Set
   `respectManualSelection: false` to keep enforcing the schedule.
6. **The clock** is read through `Intl` in `timeZone`, so DST and
   midnight-crossing windows are handled without offset arithmetic. The next
   boundary is armed exactly; a one-minute safety pass catches sleep/resume
   drift.

## Notes and limits

- Peak windows are a schedule, not a price feed. Public holidays must be listed
  in `holidays`; the plugin ships none.
- The guard uses the usage readings of the dsh-usage plugin. When dsh-usage is
  absent, or its snapshot for a provider is older than 15 minutes, only
  deeprelay has a built-in reader; other providers count as available.
- Adding a built-in provider reader is one entry in `QUOTA_ADAPTERS` in
  `lib/index.js`; the routing core never learns a provider name.
- The plugin only routes `agent` sessions through the registry. Direct
  `ctx.llm.stream()` callers (session titles, compaction) keep their own route.
- Sessions created before the plugin started are picked up by the first pass.

## Install

The package is a bundle: `dsh.bundle.patch` names `cordis.patch.yml`, which
inserts the `dsh-peak-router` row itself, and `dsh.client` declares the Web
Extensions page (`lib/client.js`). Install it like any other bundle — Plugin
Manager in the Web UI, or the same package operation from a shell:

```bash
dsh plugin --profile web add github:<owner>/dsh-peak-router#<commit>
```

then switch the `dsh-peak-router` bundle on in Settings → Plugins. Pinning the
commit keeps an update an explicit step instead of a surprise.

For work on a checkout, install the directory instead and restart:

```bash
dsh plugin --profile web add link:/path/to/dsh-peak-router
```

Restart the Host once after installing, so the patch row and the client module
manifest load. Later changes to `lib/client.js` need only a page refresh;
changes to `lib/index.js` still need a restart.

If an earlier manual install left a `- insert: dsh-peak-router` row in the
profile, remove it: the bundle patch inserts that row itself, and a second row
with the same id would mount the plugin twice. Keep any configuration as an
`- id: dsh-peak-router` override instead.

Configure it in the UI (Settings → Web Extensions → Peak Router), which stores
overrides in `<dsh home>/dsh-peak-router.json`. To ship defaults for a profile
instead, override the row by id in the profile's patch layer:

```yaml
- id: dsh-peak-router
  config:
    peakRoutes:
      - provider: deeprelay
        model: deeprelay/deepseek-v4.1-flash
    offPeakProvider: deepseek-account
    offPeakModel: deepseek-flash
```
