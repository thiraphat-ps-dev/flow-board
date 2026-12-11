# Flow Board

A kanban board for one developer. Every action is on the keyboard, columns have WIP limits, cards show how long they have been in progress, and a card can block another.

**Live:** https://thiraphat-ps-dev.github.io/flow-board/

One HTML file. No build step, no dependencies, no account, no network requests. The board is saved in your browser.

## What it does

- **Keyboard first.** Arrows or `h j k l` move the selection, the same keys with Shift move the card. `n` adds cards one after another, `Enter` opens a card, `d` sends it to Done, `u` undoes. `Ctrl K` (`⌘K` on a Mac) opens a command palette with every action and a jump to any card. The mouse works too, including drag and drop.
- **WIP limits.** Each column can have a limit. The count turns amber at the limit and red over it, and moving a card into a column that is over tells you so. The limit is a warning, not a lock.
- **Flow.** A card's clock starts when it first enters an in-progress column and stops at Done. The Flow view shows median cycle time, the time 85% of cards finish within, cards finished per day for two weeks, and the work in progress sorted by age, with anything older than that 85% mark in red.
- **Cards that block cards.** Press `b` and pick the card that has to finish first. Blocked cards get a red edge and say what they wait on, the blocker says what it holds up, and loops are refused. "Ready only" hides everything that is blocked. A blocker stops counting once it reaches Done.
- **Made for development work.** Notes are Markdown: headings, lists, code blocks, links, and checklists you can tick on the card. `#12` links to another card. A GitHub pull request or issue link shows on the card as `PR #128`. `#bug` in a new card's title becomes a label. The board exports as Markdown.
- **Several boards**, with JSON backup and import.

## Shortcuts

| Key | Action |
|---|---|
| `←` `↓` `↑` `→` or `h` `j` `k` `l` | Move the selection |
| `Shift` + the same keys | Move the card |
| `1` … `9` | Jump to a column |
| `n` | New card in the current column |
| `Enter` / `e` | Open the card / open it with the notes ready to edit |
| `d` | Move the card to Done |
| `b` | Pick a card that blocks this one |
| `x` or `Delete` | Delete the card |
| `u` | Undo |
| `/` | Filter by text, label or `#12` |
| `r` | Show only ready cards |
| `g` | Flow |
| `?` | This list |
| `Ctrl K` / `⌘K` | Command palette |

Click a column's name to rename it, set its WIP limit, move it, or say whether its cards are waiting, in progress or done.

## Limits

- One person, one browser. The board lives in this browser's local storage: it does not sync between devices, and clearing site data removes it. Download a backup from the command palette if the board matters.
- No due dates, assignees, attachments or comments.
- Undo covers the last 80 changes and is lost when the page reloads.
- The Markdown is a small subset: no tables, images or nested lists.
- Flow numbers come from when cards were moved on this board, so they mean little until a handful of cards have reached Done.

## Privacy

The page has a Content-Security-Policy of `default-src 'none'`, which blocks every network request it could make. Your board never leaves the browser unless you export it.

## Run it

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 4183
```

## License

MIT
