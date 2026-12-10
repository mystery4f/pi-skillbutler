# ADR-0012 — A skill directory may be a link to a directory

Status: accepted (2026-12-10).

## Context

A managed root holds one entry per skill, and the scanner kept an entry only when
`readdir(root, { withFileTypes: true })` reported `isDirectory()`. Node answers that from `lstat`,
so a symlink — or a Windows junction — is reported as `isSymbolicLink()` with
`isDirectory() === false`, on every platform. A skill reached through a link was therefore absent
from the inventory.

On this machine the shape is real and large: `~/.agents/skills` holds 41 links into
`~/.config/magpie/library/skills`, all of them resolvable. pi itself follows the links, so those
skills load, appear in the system-prompt list, and resolve for `$name` through the host fallback
(`src/index.ts` `fileOf`, which reads `options.skills`). Only this package could not see them:
`/skillbutler` did not list them, their preferences could not be managed, and the `$` popup reached
them solely through the host list.

`$name` therefore worked; what was broken was everything the inventory owns. The earlier suspicion
that a link breaks `$name` was wrong, and the fix must not try to repair a path that already works.

## Decision

`listDirectories` accepts an entry in two cases:

- `entry.isDirectory()` — unchanged, no extra syscall, for the ordinary layout.
- `entry.isSymbolicLink()` and one `stat(join(root, entry.name))` that reports a directory. `stat`
  follows the link, so a junction and a symlink are one case; a link to a file, a dangling link, a
  link loop (`ELOOP`) or a target the process may not read (`EACCES`, `ENOENT`, `ENOTDIR`) is skipped
  like any other entry without a `SKILL.md`, never thrown.

Nothing downstream changes. The directory name still loses to the frontmatter `name`, the first root
still wins and records `shadowedSkillFile`, and the watcher still observes the root level, where
creating or removing a link is the same rename event as creating or removing a directory (ADR-0011).

## Alternatives considered

- **Scan the link target's directory as a second root.** The library path is not a managed root, it
  would hardcode magpie's layout, and a skill present as both a real directory and a link would be
  listed twice with no shadowing rule to settle it.
- **`stat` every entry, links or not.** One syscall per skill on every scan and on every watch
  debounce, for nothing: a real directory is already known to be one.
- **Treat any symlink as a skill directory.** A link to a file or a dangling link would be counted
  as a skill and then silently drop out at the `SKILL.md` read, leaving `count` wrong.

## Consequences

- A linked skill behaves like a real one: listed by `/skillbutler`, governed by preferences, offered
  by the `$` popup from the inventory rather than from the host fallback.
- One `stat` per linked entry per scan; 41 on this machine, none on a root without links.
- Editing a `SKILL.md` through a link edits the target. That is the intent — a library shared by
  several tools must stay one file — but a preference is still keyed by skill name, so two roots that
  link to the same target share one preference entry.
- The unit test creates its link with `fs.symlink(..., "junction")` on Windows, which needs no
  elevation, so the Windows CI job exercises the same path as the POSIX one.