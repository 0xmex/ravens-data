# Ravens data

What Arma Reforger mods cost under the two script limits all scripts of a server share, measured by server admins
with [Muninn](https://github.com/ravens-arma/ravens) and collected here. The table: **https://ravens-arma.github.io/ravens-data/**

## The problem

All scripts of a server, the game's and every mod's, are compiled into one script module, and that module has two
limits. Bohemia publishes no number for either, there is no script API to read them, and a server over a limit never
gets far enough to tell you which mod did it:

1. **Functions and generic types.** Each script function that is called somewhere counts, and each new generic type
   too (`array<ref T>` about 14 functions, `array<T>` about 6). Over the limit the scripts compile, then the server
   crashes: `Virtual Machine Exception`, `Function: '#InitGlobals'`, a stack line in whatever file came last, then
   `Application crashed!`.
2. **Static initializers.** Every statically initialized value (`static ref array<int> A = {1};`, default values of
   parameters too) goes into one generated init function with an instruction limit. Over it the module does not
   compile: `Too many instructions per function` for each value that did not fit, then `Can't compile "Game" script
   module!`.

In both cases the file named in the log only came last in compile order, often a vanilla file. The server worked
yesterday and does not start today: one mod update was enough. Large modsets (100 mods and more) are close to both
limits, and nothing tells an admin which mods take how much.

## What we found

Muninn measures the room left under each limit exactly: it adds probe declarations to the server until it does not
start any more, about 30 starts of a few seconds in a binary search. Measured on Arma Reforger 1.9.0.42 (engine
193598, Linux dedicated server):

- **Vanilla leaves 4,557 functions/types and 774 static initializers** (4,558 crash, 775 do not compile, repeatably).
  That matches the 4,560 to 4,565 types reported on 1.9.0.37 ([ARGF-881](https://report.bistudio.com/issues/ARGF-881)).
- **A mod's share differs hugely:** a 7-mod scenario modset took 1,690 of the 4,557; a single large AI mod about
  1,600; a small scenario mod under 100. Count of files or download size say little about it.
- **A share can be negative.** Mods that replace vanilla scripts can free room: a modset left 778 static
  initializers, 4 more than vanilla.
- **What does not count:** empty or never called functions, classes, members, constants, string literals, function
  length, repeated calls; `static const` values and `static int` with a constant value.
- **A mod alone is the only fair measure.** Inside a modset a mod's cost depends on the others (shared generic types,
  replaced scripts), so this table holds each mod with only the mods it needs, against a start without mods.
- **The number of `Too many instructions` lines** says how much did not fit, but not in a fixed unit; the probe
  measurement does.

The method and every measurement: [DESIGN.md, "Script limits"](https://github.com/ravens-arma/ravens/blob/main/docs/DESIGN.md#script-limits-6-december-2026).

## Sources

- Bohemia tracker [ARGF-881](https://report.bistudio.com/issues/ARGF-881): the functions/types limit, with about 600
  test runs on what counts (assigned, no answer from Bohemia yet on 6 December 2026).
- Bohemia feedback tracker [T200535](https://feedback.bistudio.com/T200535): the static initializer limit.
- Workshop mod [InitGlobals Budget Fix](https://reforger.armaplatform.com/workshop/B8ED52DBF80F518C): moves the
  statics of 223 vanilla scripts to first use to free room; reports a 112-mod list "over the limit by about 74 units".
- Mods that moved their statics out of the shared init: [ArmaCommanderReforger PR #185](https://github.com/propst-design/ArmaCommanderReforger/pull/185),
  [Life-Framework issue #2756](https://github.com/Life-Framework/Life-Framework/issues/2756).
- [Our own measurements](https://github.com/ravens-arma/ravens/blob/main/docs/DESIGN.md#script-limits-6-december-2026) with [Muninn](https://github.com/ravens-arma/ravens) (`muninn initcost -limits`),
  repeatable on any machine.

## How a value gets here

1. An admin measures on their own machine: `muninn initcost -config config.json -alone -limits` (or
   `-mods <GUID>,<GUID>`). Each mod is started with only the mods it needs and compared with a start without mods.
2. At the end Muninn asks whether to submit and opens the [issue form](https://github.com/ravens-arma/ravens-data/issues/new?template=submit.yml)
   filled in. The admin checks it and submits it under their own GitHub account.
3. A GitHub Action checks it with `muninn data add` (schema, plausible values, nothing like a path or server
   address), files it into `data/`, replies with each mod's status and closes the issue.

**Measuring workflow:** every day `measure.yml` checks the mods of [watchlist.json](watchlist.json) on the Workshop
and measures those whose current version (or the current version of a mod they need) has no value yet; after a game
update all of them. Each group of mods runs on its own GitHub runner and ends in an issue labelled `ci-review`. The
maintainer reviews it: the label `measurement` files it like any submission, closing it drops it. Its values are
marked **ci** and never confirm themselves: a person's measurement confirms them.

**Measurement requests:** no Muninn and no server of your own needed. Open a
[request](https://github.com/ravens-arma/ravens-data/issues/new?template=request.yml) with the mods of your modset
(or drop your `config.json` on Muninn's page, tab "Measure modset", which fills it in; the file stays in your
browser). `request.yml` answers with one line per mod: already measured (with the results), already waiting, or
added with the run expected to measure it. The key is mod and version, so your version is measured even when others
are in the data. The measuring workflow takes the queue ([ci/requests.json](ci/requests.json)) run by run, within
the rules in [ci/rules.json](ci/rules.json): mods and download size per run, the longest wait, requests per week.
What does not fit is not queued, and the reply says how to measure it yourself. A first request waits for a
maintainer's approval; the results go through the same review as every measurement of the workflow.

## Why the values can be trusted

- **Exact measurement:** the limits are counted in probe declarations up to the limit, and script files, classes and
  static memory are the engine's own counts. Repeated measurements give the same numbers on any machine. Compile and
  load times depend on the machine; they are kept for information only.
- **Fixed key:** game version, the mod's version, and the versions of the mods it was measured with. Only
  measurements of a mod alone count; a mod's cost inside a modset depends on the other mods.
- **Append only:** a value is never changed. A game or mod update gives a new key; the old values stay as history.
- **Status, not trust:** *submitted* (one measurement), *confirmed* (two or more people, same values), *differs*
  (measurements disagree: flagged and shown separately, never averaged), *withdrawn* (see below).
- **Withdrawn, not deleted:** a submission shown to be wrong (a Muninn bug, a broken game build) is taken back by the
  maintainer with a comment `/withdraw <reason>` on its issue. It stays in the history with the reason and counts
  nothing; the mod is measured again.

## Files

| Path | Content |
| --- | --- |
| `data/index.json` | one line per key, for the page and for tools |
| `data/mods/<GUID>.json` | a mod's keys with every submission (who, when, platform, Muninn version, values, times) |
| `data/vanilla.json` | the room under the limits without mods, per game version |

A submission carries only mod GUIDs, names and versions, the game version, the server's OS, Muninn's version, the
numbers, and the submitter's GitHub login (public on the issue anyway): no server names, players or configs.

License: the data is CC0 (public domain); the page and the workflow are MIT; the font, JetBrains Mono, is OFL 1.1.
