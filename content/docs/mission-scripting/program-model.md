---
title: "How a script runs"
date: 2026-11-16
description: "Callbacks, transactions, faults, limits, the sandbox and what survives a reload."
weight: 30
---
This page explains the life of a script: how it loads, when each callback runs, what a callback may
do, and what survives a reload. The rules come from `src/server/activity/mission/mission_script_vm.cpp`
and the `mission_script_runtime*.cpp` files.

## The program table

A script is one Lua chunk. It must return one table. That table is the **program**.

```lua
return {
    initial_state = mission.states.STATE_80B48062_0002_0001_80B4805D,  -- optional
    on_start = function(context, state) end,                           -- optional
    on_load = function(context, state) end,                            -- optional
    on_event_region_changed = function(context, state, event) end,     -- optional, one per kind
}
```

| entry | type | when it runs |
|---|---|---|
| `initial_state` | a `mission.states` row, or `{region_index = n, spawn_set_hash = h, omit = {...}}` | read once when the script opens |
| `seed_omit` | a list of up to 32 slots | read once when the script opens |
| `on_start` | `function(context, state)` | once, the first time the mission starts |
| `on_load` | `function(context, state)` | instead of `on_start`, when a started mission is opened again |
| `on_event_<kind>` | `function(context, state, event)` | once per event of that kind |

Rules:

- Every entry is optional. A missing callback costs nothing. Its events are not even queued.
- A value that is not a function is an error at load.
- A single catch-all `on_event` is refused. Write one callback per kind.
- The return value of a callback is ignored.
- `spawn_set_hash` names the authored spawn points the client filters its spawn by. It answers the
  arrival and every later host move into a slice set of the bubble that declares the set. Without
  it the client scores every loaded point named `default` and can land anywhere on the map. The
  generated SDK carries no spawn sets, so the hash is written out. A spawn set picked by hand at
  launch wins over it.
- `omit` lists up to 32 slots. Their objects stay out of every seed the mission selects.
- `seed_omit` does the same, and also covers the arrival seed the mission adopts without selecting
  a state.

## Event callbacks

| callback | fires when |
|---|---|
| `on_event_region_changed` | the client now stands in a new region |
| `on_event_client_state_changed` | the client sent a state report, or the host's arrival answer reached it |
| `on_event_player_trigger` | an armed type-31 trigger reported the player |
| `on_event_trigger_entered` / `on_event_trigger_exited` | a type-30 occupancy monitor changed |
| `on_event_trigger_state` | a type-30 occupancy monitor sent a report, changed or not |
| `on_event_squad_state` | a squad's alive count, slot counts, removal flag, alert level or objective costs changed |
| `on_event_squad_member_lost` | one member slot's count rose; read as a loss, unverified |
| `on_event_entity_spawned` | never raised yet; no report carries a spawn |
| `on_event_entity_died` | a squad alive count fell |
| `on_event_squad_provoked` | the first damage to a watched squad was accepted |
| `on_event_damage_state` | a damage monitor or a combatant damage pool changed |
| `on_event_object_state` | a type-4 object changed presence, interaction, owner or capture plate |
| `on_event_object_interacted` | a player used a type-4 object; once per object generation |
| `on_event_device_state` | a device reported new values, or a device request was applied |
| `on_event_ghost_link_state` | a Ghost scan level changed |
| `on_event_hop_on_state` | the client applied a hop-on attach or detach |
| `on_event_engagement_state` | a type-70 engagement sensor's members or value changed |
| `on_event_integration` | a Vex sacrifice trigger reported |
| `on_event_actor_path_state` | an actor's program, movement or passenger delivery level changed |
| `on_event_scene_finished` | an authored scene reported it finished |
| `on_event_scene_output` | an authored scene reported one of its `mission.SceneOutput` triggers |
| `on_event_objective_progress` | an objective task counter rose |
| `on_event_cinematic_started` | a cinematic started |
| `on_event_cinematic_terminated` | a cinematic ended, or its start was refused |
| `on_event_cinematic_skip_requested` | a player asked to skip a cinematic |
| `on_event_fireteam_state` | the party's alive, dead or unknown count changed; private missions only |
| `on_event_session_joined` / `on_event_session_left` | another player joined or left this activity |
| `on_event_timer_elapsed` | one of your timers ran out |
| `on_event_phase_entered` | a callback changed the phase |
| `on_event_effect_result` | one of your requests reached its final outcome |
| `on_event_entity_slots_requested` | the client asked for entity slots |
| `on_event_sensor_sense_updated` | the client sent a sensor report; low level |
| `on_event_incident_received` | the client sent an incident; low level |
| `on_event_client_message_received` | the client sent another routed message; low level |
| `on_event_scriptable_override_transport_staged` | any request body reached the network queue; low level |
| `on_event_auth_state_transport_staged` | a host lifetime-state body reached the network queue; low level |
| `on_event_incident_transport_staged` | a host incident body reached the network queue; low level |

The fields of each event are in [Lua API reference](/docs/mission-scripting/lua-api/).

Some kinds exist in the enum but never reach a script: `auth_state_committed`,
`auth_state_canceled`, `incident_queued`, `incident_canceled`, `incident_refused`,
`scriptable_override_committed`, `scriptable_override_canceled` and `operator_refused`. They
carry no client generation, so the runtime drops them. Do not write callbacks for them.

### The first report

Some events skip the first report of a slot. The host only records the value, and the event comes
on the next change.

| event | on the first report |
|---|---|
| `trigger_entered`, `trigger_exited` | silent |
| `trigger_state` | fires; `continuity` is `baseline`, or `missing_counter` when the report has no record counter |
| `scene_finished` | silent |
| `scene_output` | silent; each output raises once per scene run, and a new activation token starts a run |
| `objective_progress` | silent |
| `entity_died`, `squad_member_lost` | silent |
| `squad_state` | fires, with `initial_observation = true` |
| `engagement_state` | fires, with `first_report = true` |
| `device_state` | fires, with `first_report = true` |
| `object_state` | fires once the object's generation and state are known |
| `damage_state`, `ghost_link_state`, `actor_path_state` | fire once the level is complete |

A new attempt clears these records, so the first report after a restart follows the same rules. A
new client generation clears them too, for example when the client rebuilds its activity.

## Loading

```c
/* What happens when an activity attaches. */
source = read_file_from_loaded_mods("scripts/<stem>/<stem>.lua");  /* last loaded mod first */
if (!source) source = read_file("scripts/<stem>/<stem>.lua");
if (!source) source = read_file("scripts/activities/a_<index>_<hash>.lua");
if (!source) { log("open no_script"); return; }

compile(source);                      /* text only; max 128 KiB */
program = run_chunk();                /* your top-level code runs here */
capture(program);                     /* reads initial_state and the callbacks */
restore_mission_state();              /* variables, timers, phase, pending requests */

if (mission_already_started) {
    call(program.on_load);
} else {
    if (program.initial_state) {
        select_state(program.initial_state);
        wait_until_published();       /* inputs and timers wait too */
    }
    call(program.on_start);
}
```

- A mod's script replaces the base script of the same name. See [Mods](/docs/sunrise/mods/).
- A UTF-8 byte order mark at the start of the main file is ignored.
- The top-level code runs once per open. `require` calls happen here.
- The top-level code has a budget of 100 million instructions, so large generated modules load.
- Client reports that arrive before the start are kept and delivered after `on_start`.

## The script file name

The runtime builds a file stem from the activity's internal name, or from its display name when the
activity has no internal name:

```c
/* Folding "Mission Deadzone-2" gives "mission_deadzone_2". */
stem = lowercase(name);
stem = replace_runs_of_non_alphanumeric(stem, "_");   /* none at the start or the end */
if (stem is empty) stem = "unnamed";
if (stem starts with a digit) stem = "_" + stem;
path = "scripts/" + stem + "/" + stem + ".lua";
```

If that file does not exist, the runtime tries `scripts/activities/a_<index>_<hash>.lua`, with the
activity index as four decimal digits and the definition hash as eight hex digits.

The in-game "Script" page shows the exact path it looks for. See [Finding things in game](/docs/mission-scripting/finding-things/).

## A callback is a transaction

Each callback runs against a private copy of your state. Nothing it does is visible outside until
it returns.

```c
Candidate copy = committed_state;         /* variables, timers, phase */
ok = run_callback(&copy);                 /* every variable, timer and request lands here */
if (ok) {
    committed_state = copy;
    outbox_append(copy.requests);         /* requests go out in the order you made them */
} else {
    discard(copy);                        /* nothing happened */
    fault_program();                      /* see below */
}
```

So:

- Inside one callback, `state:variable(k)` returns what you set earlier in the same callback.
- Requests leave only after the callback returns.
- A request made in a callback cannot have a result yet in the same callback.

## Errors fault the program

Any Lua error in a callback stops the whole program. This includes `error`, a failed `assert`, a
wrong argument to an API call, running out of instructions, and running out of memory.

After a fault:

- The callback's changes are thrown away.
- No more callbacks run for this mission.
- The log gets a warning with the Lua error text.
- The "Script" page and the Mission Script HUD overlay show the error.
- Reopening the same state faults again. Only a script reload clears the fault, and only once the
  mission has started. A fault in the top-level code or in `on_start` needs a new launch of the
  activity.

`pcall` works as usual for your own errors, but an instruction or memory overrun cannot be caught.

Refused requests are not faults. They come back as an `effect_result` with outcome `refused`.

## Limits

| limit | value |
|---|---|
| main script size | 128 KiB; split larger code into modules |
| instructions per callback | 5,000,000 |
| instructions while opening | 100,000,000 |
| Lua memory per mission | 64 MiB |
| mission variables | 512 |
| mission timers | 32 |
| variable or timer name | 1 to 63 bytes of `A-Z a-z 0-9 _ - . /` |
| string variable value | up to 127 bytes |
| timer delay | 0 to 4294967295 ms |

## The sandbox

The script runs in Lua 5.4 with a reduced standard library.

| available | removed |
|---|---|
| `assert`, `error`, `ipairs`, `select`, `type`, `tostring`, `tonumber`, `rawget`, `rawset`, `setmetatable`, `pcall`, `require` | `pairs`, `next`, `print`, `warn`, `load`, `loadfile`, `dofile`, `collectgarbage`, `getmetatable`, `rawequal`, `rawlen`, `xpcall` |
| `string` library | `string.find`, `string.match`, `string.gmatch`, `string.gsub`, `string.dump` |
| `table` library | nothing |
| `math` library | `math.random`, `math.randomseed` |
| | `io`, `os`, `debug`, `coroutine`, `utf8`, `package` |

What this means in practice:

- **No `pairs`.** You cannot walk a table with string keys. Keep lists as arrays and walk them with
  `ipairs` or a number loop. Use string-keyed tables only for lookups.
- **No `print`.** Store values in mission variables and read them in game. See
  [Debugging a script](/docs/mission-scripting/debugging/).
- **No pattern matching.** Use `string.sub`, `string.byte` and `==`.
- **No `math.random`.** Call `context:random()` for a server random number. See "Random numbers"
  in [Recipes](/docs/mission-scripting/recipes/).
- `setmetatable` works, but a metatable with `__gc`, `__mode` or `__close` is refused.
- `require` takes names made of letters, digits, `_` and single dots only.

## What survives a reload

A reload, a reconnect or a data change can close the Lua state and open it again. Then `on_load`
runs.

| survives | lost |
|---|---|
| mission variables | every Lua local and upvalue |
| mission timers (unless the attempt changed) | module-level tables you filled at run time |
| the phase | request key handles you kept in Lua |
| requests not yet delivered | |
| per-save flags; they also outlive the activity | |

Rules that follow:

- Keep every fact that matters in a variable.
- To match an `effect_result` after a reload, store `key.value` in a variable. Compare it with
  `event.request_key.value`.
- `on_load` must not replay work that is already done. Check your variables first.
- Constant tables built at the top of the file are fine. The top-level code runs again on every
  open.

### A script reload

**Reload script** on the Script page, or **Update running game** in Sunrise Studio, asks for a
script reload. The running program keeps going until its replacement is ready.

```c
/* One reload request. */
targets = programs_named_by(request);   /* started programs: all, or one mod's */
for (each target) {
    source = read_script(target);       /* the same lookup as Loading */
    compile_and_run_top_level(source);  /* in a new Lua state */
}
wait_until_safe(targets);               /* no request, client report, timer or event in flight */
for (each target) {
    restore_mission_state();            /* variables, timers and phase */
    call(program.on_load);              /* in the new state, before the swap */
}
swap_all(targets);                      /* all programs together, or none */
```

- **Reload script** reloads every started program. **Update running game** reloads the started
  programs of that mod: its scripts, programs that loaded one of its files, and the mods that
  depend on it.
- If any target fails, no program is replaced. The old programs keep running, and the request
  answers with the first error.
- A mission that never started is skipped. It keeps its old program until you launch it again.
  When no started mission is left, the answer is "no started mission uses this script".
- A reload clears a fault, unless the faulted state still holds requests that were never
  delivered.
- Library modules load again too, because the new Lua state starts empty.
- When `on_load` changes the phase, `phase_entered` fires after the swap.

## Order of events

- Client reports are delivered in the order the client sent them.
- One client packet can raise several events. The report callback runs first, then the events
  derived from it, in this order: fireteam, trigger, engagement, Ghost link, object, hop-on, damage
  monitor, actor path, squad, combatant damage, device, scene, objective.
- An incident raises `player_trigger`, then `integration`, then the cinematic events.
- A state report raises `region_changed` after the report itself.

## Requests are delivered one at a time

Your requests form a queue. The host works on the first one until it reaches an outcome.

```c
/* Delivery of one request. */
reserve_host_revision();              /* most requests use exactly one */
wait_host_commit(2 s);                /* else: refused */
wait_network_queue(15 s);             /* else: cancel is requested */
/* 60 s after the first try at most, else: expired */
report(effect_result);
```

- While a request is being delivered, no other event, input or timer runs for this mission.
- Effect results are delivered after the whole queue is empty.
- `select_state`, `restart_checkpoint`, `teleport`, `hold_spawn`, `send_incident` and
  `actor_command` finish locally, with no host revision.

### Outcomes

| outcome | meaning |
|---|---|
| `transport_staged` | the request body reached the network queue; for a local request, it succeeded |
| `refused` | nothing was sent; the preconditions did not hold |
| `expired` | 60 seconds passed before it was sent |
| `canceled` | the host dropped it before sending, for example after the client reloaded |
| `queued` | `send_incident` only: the host accepted the incident into its send queue |

`transport_staged` does not prove the client applied it. For devices, wait for
`slot:applied{channel}` or `event:applied_request{channel}` instead.

## Timers

- `context:start_timer(name, ms)` sets a deadline. Starting the same name again replaces it.
- The clock is the server tick. A timer fires at most once per tick per mission, and can fire late.
- A timer does not fire while a request is being delivered or while client reports are waiting.
- The timer is removed before its callback runs.
- Timers survive a reload. A timer that ran out during the reload fires soon after `on_load`.
- A new attempt clears all timers.

## Attempts

An attempt starts at 1. Only one thing starts a new attempt: an accepted
`context:restart_checkpoint{region, spawn_set_hash}`.

When a new attempt starts:

- all timers are cleared
- device request records and squad population records are cleared
- the first report of each world value is recorded silently again
- events and requests from the old attempt are dropped
- `fireteam_state` is sent again

Variables and the phase are kept. `lib.flow` uses `context.attempt_generation` to reset its own
progress. See [The shared script libraries](/docs/mission-scripting/libraries/).

## Public and private activities

`context.activity_role` is `"public"` or `"private"`.

- `fireteam_state` fires only in private activities.
- A public activity refuses `restart_checkpoint`, `teleport` and `select_state` with
  `retire_placed_props`.
- `set_channel` and `fire_trigger` work only in private activities (unverified).

A destination with public regions runs your script twice for each player: once as the private
activity and once as the public one. Each has its own variables and timers. Guard the work that
must happen once:

```lua
if context.activity_role ~= "private" then return end
```

When the public activity has no script, a player trigger or an occupancy report from a public
region goes to the private activity's mission. It arrives as that player's input, so the private
script can arm a trigger there and react to it.
