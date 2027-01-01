# Actions

Workspace actions in every format that holds one: small functions a document carries, which keep a value in it or show one live. They're specified in workspace-protocol's `docs/actions/` (`reference.md` names every trigger, request and result; `in-files.md` says where each format keeps them).

A Markdown document's text holds only the markers; its actions are files in its assets folder (`Name.assets/actions/`, or `assets/actions/` in a TextBundle), so copy that folder with it. A canvas and a `.table` still hold theirs inside their own file.

Every value says when it last ran, so whether its action ran can be seen at a glance. An action that's stopped leaves its last value in the file, because a kept value is part of the document.

All of these but this README, `templates/` and `games/` are made by [`scripts/make-actions.py`](../../scripts/make-actions.py). Change the script and run it again rather than editing a fixture by hand.

| Fixture | What it has |
|---|---|
| `Every Action.md` | One section for each kind: on opening; `:fresh` (kept for a while); fetching from the web, one action in three places with their own inputs; on a tap; on a clock (a cron string, a cron map with a zone, and one moment); on a change to another file, reading text, a `.table` and a canvas; `{:show …}` (live, never saved) and keep and show together; and every way a run fails: an expired certificate (`error`), a host it didn't declare (`refused`), a misspelt function (`failed`), too much work (`timeout`), and `env/locate` and `env/ask`, which apps don't answer yet (`denied`). It ends with a marker written in code, which never runs. |
| `Every Action.textbundle`, `Every Action.textpack` | The same document as a TextBundle and a TextPack, without the section that reads files beside it. |
| `Every Action.canvas` | Text nodes kept by actions: on opening, from the web, every minute, on a change to `Packing.txt`, and when run by hand. Each starts as `—`, which an action may fill; other words are a person’s own, and it leaves them. |
| `Every Action.table` | Places whose `coords` are looked up when their `city` is edited (`[:edit "city"]`, kept 30 days), and an `opened` time kept as the table opens. |
| `Packing.txt`, `Budget.table` | What the document and the canvas read. Edit them to make the actions that watch them run again. |

Run through the engine on 28 Nov 2026 with every action allowed: each ran, waited or failed as its section says.

## Games

[`games/`](games/) has two documents to play. They try taps on parts of a value, press and hold, and what's kept on the device. Nothing is saved in the file. To play one, copy the document and its `.assets` folder together. They need a version of Workspace that knows about taps on parts.

| Document | How to play |
|---|---|
| `Minesweeper.md` | Tap a square to open it. Press and hold to flag a mine, or to start a new game. |
| `Daily Word.md` | Tap the letters to spell a five-letter word, then ↵. You have six guesses. The word is the same for everyone and changes at midnight UTC. |

The actions are written by hand. Change the size or the mines in Minesweeper's marker: `{:size 8 :mines 10}`.

## Templates

[`templates/`](templates/) shows how a kept value looks: formatted text, lists, tables and table columns, made by EDN templates. It's written by hand, not by the script; see [`templates/README.md`](templates/README.md).
