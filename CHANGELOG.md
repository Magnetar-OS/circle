# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/); versions follow
[Semantic Versioning](https://semver.org/).

## [Unreleased]

## [1.6.8] - 2026-12-26

### Changed

- Rebuilt against the current COSMIC libraries (libcosmic `ea55b48`).
- Built with Rust 1.101.0, now the minimum supported version (was 1.100.1).
- Built on zbus 6.9, cosmic-pim 8.0.2 and cosmic-ext-widgets 1.3.5.

## [1.6.7] - 2026-12-22

### Changed

- Rebuilt against the current COSMIC libraries (libcosmic `19129b6`).
- Built on cosmic-pim 8.0.1.

## [1.6.6] - 2026-11-28

### Changed

- Rebuilt against the current COSMIC libraries (libcosmic `009fb9d`).
- Built with Rust 1.100.1, now the minimum supported version (was 1.100.0).
- Built on cosmic-pim 7.

## [1.6.5] - 2026-11-20

### Changed

- Rebuilt against the current COSMIC libraries (libcosmic `be7937d`).
- Built with Rust 1.100.0, now the minimum supported version (was 1.99.1).
- Built on cosmic-pim 6, zbus 6.5 and qrcode 0.15.

## [1.6.4] - 2026-11-07

### Changed

- Rebuilt against the current COSMIC libraries (libcosmic `dd108aa`).
- Built on zbus 6 and cosmic-pim 5, as libcosmic now is.

## [1.6.3] - 2026-11-01

### Changed

- Built on cosmic-pim 4.1 and cosmic-ext-widgets 1.3.1, and the latest
  releases of its other dependencies: tokio 1.54 and rust-embed 8.13.

## [1.6.2] - 2026-11-01

### Changed

- An empty address book shows a centred empty state with New contact and
  Add account… buttons, instead of one grey line in the corner of the list.
- The selection-mode toggle beside the search field is a "Select" button
  rather than an unlabelled check mark, and is hidden while the list is
  empty.
- The search field's clear button appears only once there is text to clear.
- "Select a contact to see their details." is centred in the detail pane,
  and left out while there are no contacts to select.

## [1.6.1] - 2026-11-01

### Changed

- Built on cosmic-pim 4 (rusqlite 0.41).

## [1.6.0] - 2026-11-01

### Changed

- Rebuilt against the current COSMIC libraries (libcosmic `95236a9`).
- A contact opened from the launcher, and a mail started from it, run as
  their own unit of the user's systemd session, through libcosmic's new
  launcher.

## [1.5.0] - 2026-10-21

### Changed

- Rebuilt against the current COSMIC libraries (libcosmic `430f3d4`) with
  Rust 1.99.1.
- Escape pressed in a text field now does what Escape does elsewhere in the
  window — closes the open dialog, review or editor, or clears the
  search. It used to only take the focus out of the field, so it took a
  second press.

## [1.4.0] - 2026-10-13

### Added

- Add account opens the desktop's Accounts window, which takes an address and
  works out the rest; the account it adds brings mail and calendars to
  Envelope and Slate too. The server form stays, as Add a server, for a
  CardDAV server typed in by its address, and opens by itself where the
  Accounts window is not installed.
- An account added in another application — the Accounts window, Envelope,
  Slate — appears on the Accounts page within a couple of seconds, without a
  restart, and its contacts are fetched at once.
- An account GNOME Online Accounts keeps has a Manage in Accounts button
  instead of Remove: it opens the Accounts window, where it is removed.
  Removed here, it was linked again from GNOME Online Accounts. Without the
  Accounts window installed, Circle says where the account is kept.

### Changed

- Rebuilt against the current COSMIC libraries (libcosmic `a6ac45c`).
- Built against cosmic-pim 3. A Fastmail, Google or iCloud account made from
  its provider now finds its address books. They were looked for at the
  provider's calendar address, where there are none; accounts stored that way
  are read correctly without being added again. Yahoo, AOL, mailbox.org and
  Posteo accounts, new in this release, work the same way. An account linked
  from GNOME Online Accounts is synced with the token Online Accounts keeps.
- Built against cosmic-pim 3.2.0. A contacts server that refuses the password
  is reported as refusing it, not as a server that could not be reached.

### Fixed

- Add a server signs in to the server before it saves the account. A wrong
  password used to be saved as typed and fail later as a sync error; now the
  form stays open and says the server did not accept it.
- Each account on the Accounts page says where its contacts come from. An
  account made from a provider, or linked from GNOME Online Accounts, showed
  only its login followed by a dot; one stored by an earlier version showed
  its provider's calendar address. An account with no address books — a
  Microsoft account, a Gmail account added with an app password — now says
  so, and one GNOME Online Accounts keeps signed in says that too.
- `con ada` in the COSMIC launcher finds Ada. It never had: the launcher
  plugin was installed under `/usr/share`, where pop-launcher does not look,
  and its manifest was written in a form pop-launcher refuses to read. The
  plugin is now installed under `/usr/lib/pop-launcher/plugins` — or
  `~/.local/share` for a per-user install — with its program linked in beside
  it, and the manifest is one pop-launcher loads. It answers only queries
  that start with `con `, and those it answers alone.

## [1.3.2] - 2026-10-03

### Changed

- Rebuilt against the current COSMIC libraries (libcosmic `5a8bd94`).

## [1.3.1] - 2026-09-30

### Changed

- Built against cosmic-pim 2.2. Saving a contact without changing it no
  longer queues an upload.

### Fixed

- When a saved change cannot be queued for upload, the message says what
  is true now and offers **Retry**, which queues it again. It used to say
  the server would keep its copy until the contact was saved again, but
  saving an unchanged contact queues nothing.
- A new group, and the new cards of a `.vcf` import, are written and queued
  for upload in one step under the address book's lock, like every other
  change. They used to be written first and queued in a second step.

## [1.3.0] - 2026-09-30

### Changed

- Rebuilt against the current COSMIC libraries (libcosmic `6af8b70`).

### Added

- **Favorites.** Star a contact with the star beside their name, from a
  right-click on their row, from Edit → Add to favorites, or with Ctrl+D.
  Starred people lead the list under a *Favorites* heading, as in GNOME
  Contacts, and come first in the launcher's results. A star stays on this
  computer: it is kept with Circle's notes, not written into the card, so it
  does not sync. It survives linking and unlinking, and an undone delete
  brings it back.
- **Show on the map.** An address in the detail pane has a button that opens
  it in the maps application, as in GNOME Contacts. It appears when an
  installed application opens `geo:` links — GNOME Maps, or the web-map
  handlers KDE installs.

### Fixed

- An address with a custom label (the kind iCloud and Apple Contacts write)
  could be removed in the editor, but was back the next time the contact was
  opened; an email, phone or website with a custom label had no remove button
  at all. All four can now be removed, and the label goes with them instead
  of being left on the card labelling nothing. Emptying such an entry removes
  it too.
- A card holding two emails, phones, websites or addresses under one custom
  label (`item1.EMAIL:a` and `item1.EMAIL:b`) keeps both on a save. Any save
  used to rewrite both lines to the last value, and that loss was uploaded.
- Deleting or importing one contact in a `.vcf` holding several cards written
  in lowercase (`begin:vcard`) no longer removes or replaces everyone else in
  the file.
- An edit, delete, undo or import made while a sync pass was bringing down
  the same contact could be overwritten by the server's copy, without a word.
  Each change and its upload are now one step, which a sync pass waits for.
  A contact updated by importing a `.vcf` into a synced address book is also
  merged automatically when the server changed it meanwhile, like an edit.
- Emptying one of several emails, phones, websites or addresses under one
  custom label no longer rewrites the card: with two, the other value was
  written over both lines; with three, the emptied value was back the next
  time the contact was opened. Such an entry cannot be removed on its own,
  so the editor now says so under the row and the save keeps its value.
- Undoing a delete into a `.vcf` that is there but cannot be read (not valid
  UTF-8) is refused with an error. It wrote the deleted card alone over the
  file, removing whoever else it held.

## [1.2.0] - 2026-09-29

### Added

- **Sync conflicts can be resolved.** A contact changed both here and on the
  server used to stay parked, its edit never uploaded, with nothing but
  "1 to resolve" on the Accounts page to show for it. The Accounts page now
  lists each one with both versions' names: keep yours, take the server's,
  or — when the two edits touch different fields — merge both. When both
  sides changed the same field, pick a side for each such field and every
  other field keeps both edits.
  A contact deleted on one side and changed on the other is described as
  such, with buttons that say what they do — "Delete here too", "Restore
  server's" — instead of "Keep mine" and "Take server's".
- A sync pass that leaves your contacts needing you — an account that failed,
  address books that refused the sign-in, a conflict to decide — says so in
  a notification with a button to the Accounts page, instead of only on that
  page. It is raised when the set of affected accounts changes, so a server
  that stays down does not interrupt every background sync.

### Changed

- Built on cosmic-pim 2. The account status line on the Accounts page is
  translated (it was always English), and Circle no longer builds or ships
  the mail and OpenPGP libraries it never used.
- Delete deletes the selected contact (with the same Undo), and Ctrl+Shift+R
  syncs now. Ctrl+R stays Refresh.
- The launcher lists a linked person once, as the contact list does, instead
  of once per card.
- Rebuilt against the current COSMIC libraries (libcosmic `03d7dcb`).

### Fixed

- Re-importing a CSV with a mapped Unique ID no longer clears what the file
  does not carry. The row used to replace the contact's modelled fields
  wholesale, so a CSV with a name and a UID erased the card's emails, numbers,
  addresses and name parts. A row now only adds: a value it carries replaces
  or joins the card's, and everything else is left as it was.
- CSV import and New group honour "New contacts go to"; both used the first
  writable address book whatever the setting said.
- An account whose address books could not be reached says so on the
  Accounts page, instead of reading "up to date" because its calendars
  synced.
- Moving a new contact to another address book in the editor offers that
  book's groups. The first book's groups stayed on screen and any toggled
  membership was silently dropped on save.
- An unreadable notes record no longer lets the start-up clean-up delete the
  attachments it names; the clean-up waits until every record reads.
- Duplicate review names the number two cards actually share, not the first
  number on one of them.
- The launcher's "Send mail" works for addresses containing spaces or
  quotes.
- Email, phone and website rows without a label are labelled in the
  interface language rather than in English.
- Notes, links and their records are written crash-safely. A crash or a full
  disk mid-save could leave a torn record that the next launch skipped,
  hiding its notes or unlinking its cards. Linking two linked people now
  writes the merged record before removing the old ones, and a record that
  cannot be removed is reported instead of ignored.
- Deleting one contact from a file that holds several, in a synced address
  book, uploads the file with the others still in it. It used to delete the
  whole file from the server, taking everybody else in it along.
- Deleting a linked person's row says which card went. Only the card the row
  stands on is deleted, as with editing; the toast used to say the person
  was deleted while they stayed in the list on their other card.
- A note, contact log, cadence or attachment that could not be saved is no
  longer shown as saved. It stayed on screen until the next launch and was
  then gone. The typed note is kept in the field so it can be retried.
- Labels and birthdays are shown in the interface language. A number typed
  `cell` or `work` on the card read "cell" and "work", and months were
  always English; the standard labels and the month names now come from the
  translation, and a label only the card's own app knows is shown as
  written. The editor's label menu is translated too.
- A change that was saved but could not be queued for upload says so. It
  stayed on this device without a word, and the server kept its copy.
- When one contact of several could not be deleted, the others that were
  deleted can still be undone; the Undo used to be dropped along with the
  error. Notes that could not be removed with a deleted contact, or put back
  by Undo, and a link that could not be opened, now say so.
- A contact changed on disk by a sync or another app at the moment you
  save it is no longer overwritten. The save stops, the list shows the other
  version, the editor stays open, and the message names the file your
  version was kept in.
- The Accounts page shows accounts added or removed in Slate or Envelope
  while Circle is open; it used to show the list from when Circle started.
- Exporting with every address book hidden says so, instead of claiming
  there is no address book that can be written to.
- An attachment whose stored copy was cut short by a crash is repaired the
  next time the same file is attached, and attachments are now stored
  crash-safely.

## [1.1.0] - 2026-09-22

### Changed

- Rebuilt against the current COSMIC libraries (libcosmic `03c8f93`).

### Fixed

- Menus are laid out like Envelope's: a divider is a thin rule instead of a
  full-height empty row, and the menu is wide enough that labels are not cut
  off and shortcuts have room beside them.

## [1.0.1] - 2026-09-16

### Added

- **Attachments.** A scan, a contract, a photo of a whiteboard — kept with a
  contact and opened from the detail pane. Files are content-addressed, so
  attaching the same scan to three people stores it once, and a blob is
  deleted only when no record still names it. Nothing is written to the card:
  vCard *can* carry an attachment inline, and doing that would push a
  multi-megabyte PDF through CardDAV onto a server and into every other
  client. 25 MB per file, and the message says both numbers when something is
  over it.

- **Related people.** A card that carries relationships — vCard 4.0 `RELATED`,
  or the `X-ABRELATEDNAMES` form Apple Contacts writes — now shows them, and
  each one is a link when it names somebody in your address book. UIDs,
  `mailto:` values and plain names all resolve; a name that matches two people
  resolves to neither, and anything unresolved is kept as text rather than
  hidden. Read-only: Circle displays and navigates them but does not edit
  them.

- **Notes and keeping in touch** — the CRM layer. Timestamped notes per
  person, a "log a contact" button, and an optional cadence (weekly through
  yearly); anyone past theirs appears in a **Keep in touch** smart list in the
  sidebar. None of it is written to a card: it lives in `.crm/` beside the
  address books, invisible to the vdir layer and never sent to a server, so a
  shared book stays what other people put in it. A linked person's notes are
  the union of their cards', so linking and unlinking lose nothing; deleting a
  contact takes their notes with them, and undo brings both back.

- A conventions audit ([CONVENTIONS-AUDIT.md](CONVENTIONS-AUDIT.md)) covering
  all fifteen COSMIC checklist items with the evidence for each, the three
  problems it found, and the four places Circle knowingly diverges.
- A screenshot in the AppStream metainfo, and a translator's guide
  ([TRANSLATING.md](TRANSLATING.md)).

- **Greek**, the second language — which is what makes the project ready for
  translation contributions at all. The desktop entry, the applications-menu
  entry, and the software-centre summary are translated with it, because the
  xdgen build step reads the same catalogue the interface does.

- **Linking.** The same person in two accounts can be shown as one entry:
  tick both rows and press Link, or let Find duplicates propose them. The
  detail pane composes every card underneath — a shared address appears once,
  each value says which book it came from, and the linked cards are listed
  with an Unlink beside each. Nothing is merged: the cards stay byte for byte
  as they were and go on syncing to their own servers, so unlinking loses
  nothing. Links live in `.links/` beside the address books, invisible to the
  vdir layer and never pushed to a server.
- **Share as a QR code** (Edit → Share). A phone camera reads it straight
  into its own address book — no network, no account, no cable. The payload
  is rebuilt from the fields a phone files rather than copied from the card,
  because a real card with a photo is far past what a QR code can hold; a
  linked person's numbers all travel.
- **Texting through a paired phone.** Where KDE Connect is running with a
  device in reach, phone numbers gain a text button that hands the message to
  the phone. The button is absent otherwise rather than silently doing
  nothing, and nothing else in Circle depends on KDE Connect being installed.
  Placing calls stays with the desktop's own `tel:` handler.
- **Duplicate review** (Edit → Find duplicates). Candidates come from a
  shared address, a shared number across spellings, or names that
  transliterate alike (Γιώργος ↔ Giorgos — shown as a guess, not evidence).
  Each pair is reviewed side by side with the reason spelled out; the answers
  are Link or Not the same, and a dismissal is remembered. There is
  deliberately no merge button.

- Selection mode: the Select button beside the search field (or Ctrl+click,
  Shift+click for a range, Ctrl+A for everything) ticks rows, and the bar
  under the list deletes, exports, or adds the set to a group in one go.
- Deleting a single contact no longer interrupts with a dialog — it happens
  immediately, with an Undo toast that restores the card byte for byte.
  Deleting several at once still confirms first.
- An adaptive layout: below 640 px the panes collapse to one — list, or
  detail with a back button — and the window now shrinks to the 360 px the
  metainfo always claimed.
- Keyboard travel: ↑/↓ move through the list, Enter in the search field jumps
  to the first match, and Select all is Ctrl+A.

- CardDAV accounts and sync, in the app. The Accounts page (View → Accounts)
  lists the suite's shared accounts, adds one from a server address, a
  username, and a password, and syncs on demand; File → Sync now runs a pass
  too, and an optional background cadence (off by default) lives in settings.
  Every local edit, delete, import, and group change is queued for upload to
  the server its book is bound to.
- Generated avatars: a contact without a photo shows their initials on a
  colour seeded from their name — stable across launches, consistent between
  the list and the detail pane — so no row renders as an empty hole. The list
  now shows photos too, decoded once and cached, never per frame.
- A chosen photo is center-cropped square and scaled down to 512 px before it
  is embedded, so a camera photo does not become a 10 MB vCard. A photo that
  already fits, and anything undecodable, is stored byte-for-byte as chosen.

- Contact editing over the substrate's byte-preserving vCard patcher: names,
  emails, phones, addresses, organisation, job title, birthday, nicknames,
  websites, categories, and notes, with `TYPE` labels and one preferred entry
  per list. Photos, custom Apple labels, and every unmodelled property survive
  an edit.
- Creating and deleting contacts, with confirmation before a delete.
- Setting and removing a contact's photo, written in the card's own vCard
  dialect; inline photos display in the detail pane.
- New contacts are written as vCard 3.0 for server compatibility, with a
  settings toggle for 4.0. Existing contacts always keep their own version.
- `.vcf` import and export through the file portal. Import is keyed on UID, so
  re-importing an export updates instead of duplicating; opening a `.vcf` from
  a file manager imports it.
- Groups in the sidebar, in both the ways vCards spell them: `CATEGORIES`
  values, and `KIND:group` cards including Apple's
  `X-ADDRESSBOOKSERVER-KIND` form. Group cards can be created and deleted,
  and the editor toggles membership per group; membership edits rewrite only
  the group cards that changed, each in its own dialect.
- CSV import with an explicit column-mapping screen — samples shown per
  column, conservative pre-selection, nothing imported unconfirmed; a mapped
  Unique ID column makes re-imports update rather than duplicate.
- A pop-launcher plugin: `con <name>` searches contacts; the context menu
  copies an email or phone number or starts a mail without opening a window.
- Single-instance activation: a second launch, `--new-contact`, `--search=`,
  and `.vcf` paths all reach the already-running window.
- Copy buttons and selectable text on every value in the detail pane.
- Live reload when anything else — a sync run, `khard`, an editor — changes
  the address book on disk.

### Fixed

- The QR code's size limit was taken from the specification rather than from
  the encoder, and the two disagree — 2 953 bytes against the 2 331 the
  encoder actually accepts. A contact between the two passed the check and
  then failed to encode. The limit is measured now, by a test that finds it by
  bisection so it cannot drift.

- The QR code wrote a display heading into the card's `ORG` field, so a phone
  scanning a contact with a job title filed them under a company literally
  named "Mathematician, Acme". `ORG` now carries the company and its
  department levels as separate components and `TITLE` is its own property,
  and the payload is tested by parsing it back rather than by checking the
  text it was built from.

- A birthday with no year — `BDAY:--0415`, legal vCard and common from people
  who would rather not state an age — was not shown at all. It is now, as a
  day and a month, without inventing a year. **A related bug in the substrate
  is still open:** editing any field deletes such a birthday from the card
  entirely. Reported, with a failing acceptance test kept visible in Circle's
  suite.

- Editing any field stripped parameters from a contact's other lines —
  `X-SERVICE`, `PID`, `ALTID`, `LANGUAGE`, and a quoted `GEO=` on an address
  all vanished from a card whose *name* was edited, and the loss pushed to the
  server on the next sync. Fixed in the substrate; Circle now also pins that
  its editor mutates the entries it was given rather than rebuilding them,
  which is the half of that fix an application has to keep on its own.
- An organisation's department levels were dropped: `ORG:Company;Research;Team`
  became `ORG:Company`. They are preserved now, and shown.
- A category containing a comma was split in two by the editor, which joined
  categories with commas for display and split on every comma when saving.
  Commas inside a category are now written `\,`, the way vCard writes them.

- **A contact could be given another person's identity.** A `.vcf` holding
  several cards — which is what every export from Google, Apple and Outlook is
  — was read as several contacts that all carried the whole file as their
  source. Editing one of them then wrote that person's name, email and address
  over the *first* card in the file while leaving the first card's UID in
  place, and the edit never reached the person who made it. Fixed in the
  substrate; Circle now has a multi-card fixture and asserts, for every write
  it can perform, that the card it did not edit is byte-for-byte unchanged.
- Deleting one contact out of a shared file deleted everybody else in it.
- Two contacts whose ids differed only in a non-ASCII character shared one
  notes file, so one person's history appeared on another's card — the CRM
  store's file-name escape truncated each character to a single byte, which
  makes `α` and `±` the same name. Notes on a contact with a non-ASCII id were
  also unreadable after a restart, for the same reason in reverse. Both
  predate any release.
- **Re-importing an export deleted most of it.** Import matches a card to an
  existing contact by UID and writes to that contact's file — so importing a
  two-card export over itself wrote each card over the whole file in turn and
  left one contact. The card is now replaced inside the file, leaving its
  neighbours untouched. This is the promise "re-importing the same export
  updates rather than duplicates" doing the opposite of what it said.
- Setting a photo, or a group's membership, on one contact in a shared file
  wrote it onto a different contact's card.
- Undoing a delete overwrote the whole file, silently reverting any edit made
  to the other people in it while the undo toast was up. The undo entry now
  carries only the deleted card, and puts it back into whatever the file holds
  by then.

- Icons are named for the application id and installed where the freedesktop
  spec and COSMIC's panel look for them: `com.magnetaros.Circle.svg` scalable,
  PNGs rasterised from it at eight sizes through 512, and a monochrome
  `-symbolic` variant for the panel and the app grid. The justfile, the flatpak
  manifest and the metainfo install and reference the same names.
- Circle was shipping Slate's calendar icon — byte for byte the same file, so
  a contacts application showed a calendar in the applications menu, on the
  panel, in its own About page, and in the software centre. Replaced with a
  contact card, drawn once per size (16 through 64, plus scalable) on each
  size's own pixel grid.
- Icon lookups had no fallback chain, so a theme missing one would render a
  blank button with no warning. Every lookup now names its own replacements.
- CI built on whatever `stable` was rather than the 1.98 the project declares:
  the workflow passed a toolchain to an action, which overrides
  `rust-toolchain.toml`.
- The Rust version the manifest offered as supported was one nothing ever
  built. `rust-toolchain.toml` pinned the channel `1.98`, which floats to the
  newest 1.98.x, while `Cargo.toml` declared a 1.98.0 minimum — so every
  build, local and CI, ran 1.98.1 and 1.98.0 was never exercised. Nothing
  reported it, and nothing could: `rust-version` is a *minimum*, so a manifest
  asking for more than the pinned channel is refused outright while one asking
  for less builds in silence. Both are pinned to 1.98.1 now, and CI fails when
  they disagree.
- `circle --search=` now selects the person when the query names exactly one,
  which is what the launcher plugin's Enter always claimed to do. Two or more
  matches stay a list.

- The English catalogue defined twenty message ids twice, so half of the
  Accounts page's strings were silently shadowed by an older set. Deduplicated,
  and `tests/catalogues.rs` now fails the build on a repeated id, a missing
  translation, or one the application no longer uses.
- Every icon-only button — the mail, call, and browser actions, the remove
  buttons in the editor, and the back button in the narrow layout — now has a
  tooltip. An icon alone is not a name.

[Unreleased]: https://github.com/Magnetar-OS/circle/compare/v1.6.8...HEAD
[1.6.8]: https://github.com/Magnetar-OS/circle/compare/v1.6.7...v1.6.8
[1.6.7]: https://github.com/Magnetar-OS/circle/compare/v1.6.6...v1.6.7
[1.6.6]: https://github.com/Magnetar-OS/circle/compare/v1.6.5...v1.6.6
[1.6.5]: https://github.com/Magnetar-OS/circle/compare/v1.6.4...v1.6.5
[1.6.4]: https://github.com/Magnetar-OS/circle/compare/v1.6.3...v1.6.4
[1.6.3]: https://github.com/Magnetar-OS/circle/compare/v1.6.2...v1.6.3
[1.6.2]: https://github.com/Magnetar-OS/circle/compare/v1.6.1...v1.6.2
[1.6.1]: https://github.com/Magnetar-OS/circle/compare/v1.6.0...v1.6.1
[1.6.0]: https://github.com/Magnetar-OS/circle/compare/v1.5.0...v1.6.0
[1.5.0]: https://github.com/Magnetar-OS/circle/compare/v1.4.0...v1.5.0
[1.4.0]: https://github.com/Magnetar-OS/circle/compare/v1.3.2...v1.4.0
[1.3.2]: https://github.com/Magnetar-OS/circle/compare/v1.3.1...v1.3.2
[1.3.1]: https://github.com/Magnetar-OS/circle/compare/v1.3.0...v1.3.1
[1.3.0]: https://github.com/Magnetar-OS/circle/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/Magnetar-OS/circle/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/Magnetar-OS/circle/compare/v1.0.1...v1.1.0
[1.0.1]: https://github.com/Magnetar-OS/circle/releases/tag/v1.0.1
