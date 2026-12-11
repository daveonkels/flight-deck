# Flight Deck

A Linear-style task board that is a single HTML file. It runs entirely in your browser, on your device. An AI assistant such as Copilot can help you maintain the board, but only through text you copy and paste yourself.

**Open it:** https://daveonkels.github.io/flight-deck/

## Park It

Open or highlight one issue and press **N**. Write the next step and press Enter. The note appears under the issue in Focus and at the top of the issue itself. Click **Resumed** on the issue to clear the note (undo is available). No calendar or Copilot step is needed. Flight Deck does not include park notes in Copilot packets; like other issue data, they're included if you export your board.

## Visual briefings with work Copilot

Download `index.html` from this repository and open it locally in Edge. To bring your existing board into the updated app, use Settings → Import and select a saved Flight Deck HTML file or JSON backup.

1. Open **Briefing → Build with Copilot** (or **Copilot → Build my briefing**).
2. Choose the scope, add a question, and copy the prompt. The packet includes the supported visual kit and snapshot evidence. You can also download it as a text file.
3. Paste it into work Copilot, then paste its complete JSON reply into Flight Deck.
4. Inspect and **Save briefing**. Suggested actions have a separate **Review changes** button and never apply merely by saving the briefing.

Briefings lead with useful analysis and a recommended next move. Copilot can choose a GitHub-style 53-week completion/win calendar, completion-time scatter plot, deadline countdowns, and cumulative scheduled-versus-completed milestone lines. Charts appear together in a compact grid, with evidence and coverage details available on demand. Click calendar cells to inspect the work behind a day.

The optional motivation kit adds one of six original illustrated characters (Pip, Sprig, Zip, Summit, Glow or Moxie), a sourced quotation from Theodore Roosevelt or John F. Kennedy, and up to two locally calculated stats. Copilot selects named assets; it cannot inject illustrations or invent stat values. The crew works offline and respects reduced-motion preferences.

Copilot can choose trends (created vs. currently completed issues), aging lists, existing project milestones, and takeaways with linked evidence. The app calculates all visual values from the sent snapshot. It checks references and schema; it cannot verify the truth of Copilot's prose. Briefings show when the board or date has changed. The last six are kept on the device and included in exported board files.

**Focus** has a compact weekly-wins strip. **Briefing** holds the charts. On a project, use **Choose milestones**; on an issue, use **Record a win** for a decision or resolved blocker.

Completion time means elapsed calendar days from task creation to latest completion, including waiting; it is not hours worked or time in progress. Schedule charts use current selected milestone due dates, not a preserved original baseline or a forecast. Missing dates are reported. Quote attribution and source links are bundled offline; links open only if clicked.

Counts are not effort or impact scores. Completed-work charts count currently Done issues at their latest completion date, including sub-issues. Reopening/deleting work changes current totals; cancellation does not count as completion. The kit does not claim complete historical flow or time-in-status data.

![The board: issues grouped by status, with labels, projects, due dates and a focus list](screenshot-board.jpg)

## Entirely local

Flight Deck has no server side. There is no account, no sync, no backend and no database other than the one inside your own browser.

- **No metrics.** No analytics, telemetry, tracking, cookies, error reporting or usage counters of any kind.
- **No off-device saving.** Your board is never uploaded, backed up or synced anywhere by the app.
- **No third parties.** No CDNs, web fonts, external scripts or embedded services. The app has zero dependencies.
- **The app cannot make network requests.** This is enforced by the browser, not just promised. The page ships with this Content Security Policy:

  ```
  default-src 'none'; connect-src 'none'; script-src 'unsafe-inline'; style-src 'unsafe-inline';
  img-src 'self' data: blob:; manifest-src 'self'; worker-src 'self';
  base-uri 'none'; form-action 'none'; object-src 'none'
  ```

  `connect-src 'none'` blocks every `fetch`, XHR, WebSocket and beacon. The source contains none of those calls in the first place.

### Where your board is kept

| Place | When |
| --- | --- |
| IndexedDB in your browser profile, on your device | Always |
| A daily snapshot, also in that browser, for the last ten days of use | Always |
| A file on your own disk that you pick | Only if you turn on "Save into this file" |
| A downloaded copy or JSON export | Only when you click Download or Export |

### The honest fine print

- **Loading the app from this address** downloads its static files (the page, a manifest, three icons and a service worker) from GitHub Pages. Like any web host, GitHub can log that a request was made. Nothing about your board is in that request. After the first visit the service worker serves the app from your browser's cache, and it only ever requests those same files from this same address.
- **To avoid even that**, download `index.html` and open it from your disk. Used that way it involves no network at all.
- **The Copilot loop is copy and paste.** Flight Deck puts a prompt on your clipboard; you choose whether to paste it into an assistant, and you paste the reply back. That is the only way board content leaves your device, and it only happens when you do it.
- **Links** you write in descriptions open only when you click them.

### Check it yourself

`index.html` is one readable, unminified file. Search it for `fetch(`, `XMLHttpRequest`, `WebSocket` or `sendBeacon`: there are no matches. Or open your browser's developer tools, watch the Network tab, and use the app.

## What it does

- Grouped list and drag-and-drop board, full issue pages with Markdown, sub-issues, comments and history
- Projects, labels, saved views, filters, a Triage inbox and a short Focus list
- Keyboard first: `⌘K` for everything, `C` to create, `J`/`K` to move, `S` `P` `L` `D` to edit the issue under the cursor, `X` to select, `⌘Z` to undo, `?` for the full list
- Light and dark themes

### Working with an assistant

![Reviewing proposed changes: each field has its own tick box](screenshot-review.jpg)

1. Select issues and press `E`, or open **Copilot** and pick a recipe (Triage, Enrich, Break down, Plan my focus, Review my board, and more). A prompt is copied.
2. Paste it into your assistant.
3. Copy the reply and press `⌘V` anywhere on the board.
4. Review the diff. Untick anything you don't want, then apply. It is one undo step.

Replies are checked against exactly what the assistant was shown. A field you edited in the meantime is flagged and left unticked, and a bad id or date is skipped on its own instead of rejecting the whole reply.

## Use it

- **In the browser:** open the address above.
- **As a desktop app:** in Edge or Chrome, use the install icon in the address bar. It gets its own window and icon and starts offline.
- **From a file:** download `index.html` and open it. It works from disk with no web server. "Download a copy" inside the app gives you the same file with your board inside it.

A board opened from this address and a board opened from a file are stored separately. Move between them with Settings → Import.

## In this repository

This is the built app only.

| File | Purpose |
| --- | --- |
| `index.html` | The whole app: markup, styles and scripts in one file |
| `manifest.webmanifest`, `icon-*.png`, `favicon.svg` | Name and icons for installing it |
| `sw.js` | Service worker that keeps the app available offline |
