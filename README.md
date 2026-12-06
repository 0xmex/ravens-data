# Ravens data

What Arma Reforger mods cost under the two script limits all scripts of a server share, measured by server admins
with [Muninn](https://github.com/0xmex/ravens) and collected here. The table: **https://0xmex.github.io/ravens-data/**

When the room under the limits runs out, the server fails at start with `Too many instructions` or crashes in
`#InitGlobals`, and the file named in the log is rarely the cause. These numbers tell which mods take the room.

## How a value gets here

1. An admin measures on their own machine: `muninn initcost -config server.json -alone -limits` (or
   `-mods <GUID>,<GUID>`). Each mod is started with only the mods it needs and compared with a start without mods.
2. At the end Muninn asks whether to submit and opens the [issue form](https://github.com/0xmex/ravens-data/issues/new?template=submit.yml)
   filled in. The admin checks it and submits it under their own GitHub account.
3. A GitHub Action checks it with `muninn data add` (schema, plausible values, nothing like a path or server
   address), files it into `data/`, replies with each mod's status and closes the issue.

## Why the values can be trusted

- **Exact measurement:** the limits are counted in probe declarations up to the limit, and script files, classes and
  static memory are the engine's own counts. Repeated measurements give the same numbers on any machine. Compile and
  load times depend on the machine; they are kept for information only.
- **Fixed key:** game version, the mod's version, and the versions of the mods it was measured with. Only
  measurements of a mod alone count; a mod's cost inside a modset depends on the other mods.
- **Append only:** a value is never changed. A game or mod update gives a new key; the old values stay as history.
- **Status, not trust:** *submitted* (one measurement), *confirmed* (two or more people, same values), *differs*
  (measurements disagree: flagged and shown separately, never averaged).

## Files

| Path | Content |
| --- | --- |
| `data/index.json` | one line per key, for the page and for tools |
| `data/mods/<GUID>.json` | a mod's keys with every submission (who, when, platform, Muninn version, values, times) |
| `data/vanilla.json` | the room under the limits without mods, per game version |

A submission carries only mod GUIDs, names and versions, the game version, the server's OS, Muninn's version, the
numbers, and the submitter's GitHub login (public on the issue anyway): no server names, players or configs.

License: the data is CC0 (public domain); the page and the workflow are MIT.

## Deutsch

Was Arma-Reforger-Mods unter den beiden Skript-Grenzen kosten, die sich alle Skripte eines Servers teilen, gemessen
von Server-Admins mit [Muninn](https://github.com/0xmex/ravens) und hier gesammelt. Messen mit
`muninn initcost -config server.json -alone -limits`; am Ende fragt Muninn, ob es die Messung einsenden soll, und
öffnet das ausgefüllte Formular. Eine GitHub Action prüft die Messung und legt sie ab. Die Messung ist exakt, darum
hat jeder Schlüssel (Spielversion, Mod-Version, Versionen der benötigten Mods) genau einen richtigen Wert: Werte
werden nie geändert, nur ergänzt; eine Einsendung ist *submitted*, zwei gleiche von verschiedenen Leuten
*confirmed*, abweichende *differs* (markiert, nie gemittelt). Daten: CC0; Seite und Workflow: MIT.
