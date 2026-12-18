# Compatibility diagnostics

Loom uses a compatibility layer to route plugin work without dropping owner-domain safety. It is automatic. Operators use its output to understand a plugin path, not to choose a server setting.

## Commands

All views require `bukkit.command.tps`. Press Tab after `/loom ` for commands, after `/loom plugins ` for recorded plugin names, or after `/loom compatibility ` for `json`.

| Command | What it shows |
| --- | --- |
| `/loom` | Players online, speed, slow ticks, memory and issues. Hover over Speed, Ticks or Issues for details. |
| `/loom tps` | The seven-line display with TPS, MSPT, CPU and plugin gauges, safety counters and a status line |
| `/loom help` | Command suggestions you can select in chat |
| `/loom regions` | Worlds, active regions, scheduled tasks, waiting messages, the busiest queue and drops |
| `/loom plugins` | Up to five plugins ranked by total callback time since startup |
| `/loom plugins <name>` | One plugin's routing mode, callback time, waits, violations, latest escalation reason and three most expensive events |
| `/loom compatibility` | Tracked plugins, unsafe calls, failed changes, stricter checks, waits and the busiest event in chat. The console retains the detailed plugin, event and barrier report. |
| `/loom compatibility json` | A structured report for comparing captures or attaching to an issue |

The TPS gauge uses the one-minute rate and the configured tick target. The MSPT gauge shows the five-second average against the current tick budget, with p95 alongside it. At 20 TPS the budget is 50 ms. The plugin gauge groups native and normal profiles as fast, ordered and internal profiles as degraded, and strict profiles separately.

The plugin list includes profiles Loom has recorded. Each bar shows a plugin's share of recorded callback time. Hover for elapsed time and select a row to put that plugin's command in chat. A routing mode describes how Loom handles callbacks. Use violation counters and the log to check for errors. Callback totals include time spent waiting during dispatch and grow with event frequency. Compare two captures around the action you want to measure.

Queued tasks include future work. Hover over Tasks or Messages for completed and deferred work, or Dropped for budget skips. The console prints the details below each reading. Check whether deferrals or budget skips rise while a queue stays large before treating it as a delay.

## What Loom records

| Signal | Interpretation |
| --- | --- |
| Callback time | Elapsed time dispatching a plugin's listeners, including waits. |
| Owner handoff time | Time spent waiting for work to reach the owner domain that can run it. |
| Barrier time | Time spent in an eligible compatibility bridge. |
| Ordered or transaction work | Events that need ordering, cancellation, or mutation tracking. |
| Async violations | Bukkit or world access attempted from an unsafe async path. |
| Fallback work | A path that needs extra serialization or a stricter route. |
| Refusals | A path Loom cannot safely execute. |
| Hot events | The event names consuming the most callback time. |

High callback time usually points to plugin work. High handoff or barrier time points to cross-owner coordination. Repeated async violations or refusals point to a plugin behaviour that needs investigation.

## How event callbacks are handled

For an event, Loom inspects listener ordering, cancellation behaviour, observer listeners, and known plugin risk. It then chooses one of these actions:

- run the callback directly when it is already safe
- serialize the callback through that plugin's apartment
- use an ordered transaction when event semantics require it
- route a degraded path through a stricter fallback
- refuse the path when running it would violate ownership or blocking rules

The plugin apartment prevents callbacks for one plugin from racing each other when Loom cannot prove concurrent access is safe. It is not a global server lock.

## What to do when you see a problem

1. Record the plugin name, event name, and diagnostic counters.
2. Reproduce the action with a profile or JFR capture running.
3. Check the server log for the first owner-domain or async error around the same time.
4. Determine whether the plugin is doing expensive work, unsafe async access, or a blocking wait.
5. Fix the routing or the plugin behaviour. Do not suppress the diagnostic by weakening ownership checks.

## Notes for plugin authors

Use the shared Paper scheduling API to select the owner of each operation:

- `Entity#getScheduler()` for player and entity state; tasks follow the entity when it moves
- `Server#getRegionScheduler()` for blocks and chunks at a location
- `Server#getGlobalRegionScheduler()` for server state that belongs to no particular region
- `Server#getAsyncScheduler()` for I/O and computation without live world access

Use asynchronous teleportation and schedule follow-up entity changes through the
entity scheduler. Handle retirement when an entity disappears before a callback
runs, and cancel repeating tasks when their feature stops. Keep shared plugin
data safe when callbacks for different owners execute concurrently.

Loom recognizes explicit native and region-threading support declarations from
the primary plugin descriptor. The native declaration is `loom-supported: true`.
A `paper-plugin.yml`, when present, takes precedence over `plugin.yml`.
Declarations enable native callback routing; owner checks and violation
escalation remain active.

One plugin jar can support multiple runtimes through these shared APIs. Keep
runtime-specific internals behind separate implementations and validate the
affected behavior on each supported runtime and Minecraft version. A support
declaration does not establish that a plugin's internals are portable.

## Source map

The implementation is under:

```text
paper-server/src/main/java/io/papermc/paper/plugin/manager/compat/
```

`CompatibilityKernel` selects a route, `PluginCompatibilityProfile` records history and costs, `CompatibilityApartment` serializes legacy callbacks, and `CompatibilityDiagnostics` produces the command output.
