# Changelog

## 0.2.5

- The family list (`family.py`) knows the newest Paragon app: PR7-H (batch renamer and media manager),
  so links between the apps and the PR7-U offer find it.

## 0.2.4

- **Copied passwords stay out of Plasma's clipboard history** (Linux, PR7-OS): every copy now carries KDE's
  "secret" mark too, so Klipper neither lists it nor saves it to disk. Before, it kept every copied password even
  after PR7-PM emptied the clipboard. (Windows already had its own marks; nothing changes there.)
- **Locking the screen locks PR7-PM on Linux**: Plasma's lock screen (Meta+L, or after idle) now closes the open
  database, as Windows' lock already did. Options > "Lock when the session locks" switches both.

## 0.2.3

- The family list (`family.py`) knows the three newest Paragon apps: PR7-HW (hardware information), PR7-BK
  (backups) and PR7-TM (terminal), so links between the apps and the PR7-U offer find them.

## 0.2.2

- The family list (`family.py`) knows the four newest Paragon apps: PR7-HX (hex editor), PR7-DB (SQLite browser),
  PR7-UN (uninstaller) and PR7-LN (launcher), so links between the apps and the PR7-U offer find them.

## 0.2.1

- The family's list knows the newest apps (PR7-HB, PR7-FS, PR7-AR, PR7-WM), so links between apps and Check for Updates find them.

## 0.2.0

- **One finish for the whole family.** Choosing OBSIDIAN or AURORA here switches every Paragon app, open ones included (within a couple of seconds), and every app starts in the family's choice. PR7-PM's menu has a Finish choice now, and its group list and entry details are light in AURORA (they stayed dark).
- In AURORA, group titles and selected rows are dark and readable (they were white on the light finish).

## 0.1.1

- Knows the whole family: PR7-DU, PR7-CB, PR7-IS, PR7-PM and PR7-SM are in its list of family apps (their permanent install IDs), so the family links find them when they're installed.

## 0.1.0

- First release: a password manager that works the way KeePassXC works. Databases are KDBX 4 files (AES-256,
  Argon2) that KeePassXC, KeePass, KeePassDX and Strongbox open too. Groups, entries, the Recycle Bin, search,
  one-time 2FA codes, entry history, KeePassXC's keys, a password and passphrase generator, and CSV import
  (KeePassXC, Bitwarden, browsers). Copies are marked private and emptied after 10 seconds; it locks after 5 idle
  minutes and when Windows locks. It updates itself like the other family apps.
