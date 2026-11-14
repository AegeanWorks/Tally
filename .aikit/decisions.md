# Decisions

Why this project is built the way it is, oldest first. One entry per decision that changes a
contract, a dependency, a data format or the architecture; IDs are consecutive and never reused.

### ADR-001: One JSON ledger with integer cents and atomic, locked writes
- **Date**: 2026-10-19
- **Status**: Accepted
- **Context**: A first usable project needs a durable expense log without a database dependency,
  and money must not drift through binary floating-point rounding.
- **Decision**: Store every expense in one JSON document
  (`{"version": 1, "expenses": [{"id", "amount_cents", "category", "note", "spent_on"}]}`).
  Amounts are integer cents parsed with `Decimal`. Each save copies the current file to `.bak`,
  writes a unique temporary file, fsyncs it, then replaces the ledger; each read-modify-write holds
  `<ledger>.lock` for at most 3 seconds, and a lock older than 30 seconds is broken. Malformed JSON
  is quarantined and recovered from `.bak`; an unknown `version` is refused in place.
- **Consequences**: The file is easy to inspect, back up and edit by hand. Totals are exact. The
  whole ledger is held in memory per command, which is fine at personal-ledger scale but would need
  a different store for very large histories. Categories are free-form lowercase labels, so typos
  create separate categories rather than being rejected.

### ADR-002: Retry only sharing violations, and announce every degraded durability step
- **Date**: 2026-10-19
- **Status**: Accepted
- **Context**: The bootstrap retried every `OSError` from `os.replace` five times, so a full or
  read-only disk paid five sleeps before reporting the real cause, and a failed backup copy or
  POSIX directory fsync was discarded without a trace. AIKit's ADR-146 narrowed the same retry
  loop in the kit's own state writer.
- **Decision**: `os.replace` is retried only on `PermissionError`, with 20ms exponential backoff
  over five attempts; any other `OSError` is reported at once as a `TallyError` with the
  Error/Why/Fix triad. A failed `.bak` copy or directory fsync prints one `[WARN]` naming the path
  and the write continues, because the replacement already happened. Lock cleanup tolerates a lock
  that vanished while it was held, and breaking a stale lock that another process already removed
  is a no-op.
- **Consequences**: Transient Windows sharing violations still succeed, while ENOSPC and
  read-only failures surface immediately. A ledger can survive without a fresh backup or a
  directory barrier, but the operator sees the warning. The JSON schema, lock protocol and
  shutdown behaviour are unchanged.

### ADR-003: Edit and remove by the id `list` shows
- **Date**: 2026-10-19
- **Status**: Accepted
- **Context**: The bootstrap only appended. Correcting a typo or deleting a duplicate meant
  hand-editing `tally.json`, the one file the atomic store and backup exist to protect.
- **Decision**: Add `edit ID` and `remove ID`. `edit` changes any subset of `--amount`,
  `--category`, `--note` and `--date`, and refuses a call with no field. Both commands run through
  `StateStore.update`, so they hold the same lock, keep the same `.bak` and replace the ledger
  atomically. A missing id fails with the Error/Why/Fix triad. New ids are one past the highest
  remaining id, so deleting the newest entry frees its id for the next entry; every entry that
  remains keeps its id.
- **Consequences**: Mistakes are fixed without touching the JSON. The previous version stays in
  `.bak` until the next write. Because ids are derived from the live file, an id is a handle to a
  current entry, not a permanent historical key; a future schema that persists a counter would be
  the migration path if permanent identity is needed.

### ADR-004: Date range and month filtering for list and summary
- **Date**: 2026-10-19
- **Status**: Accepted
- **Context**: `list` only allowed filtering by category, and `summary` always totaled all recorded
  expenses across the lifetime of the ledger. Users need to inspect and summarize expenses for
  specific periods, especially by month or custom date windows.
- **Decision**: Add `--from YYYY-MM-DD`, `--to YYYY-MM-DD`, and `--month YYYY-MM` (`-m`) options
  to both `list` and `summary`. `--month` resolves to inclusive start and end dates based on the
  calendar month (handling leap years). Combining `--month` with `--from` or `--to`, or specifying
  `--from` after `--to`, fails cleanly with the Error/Why/Fix triad. The stored ledger schema is
  unchanged; filtering operates on ISO-8601 string bounds during retrieval.
- **Consequences**: Users can analyze periodic spending without third-party tooling or spreadsheet
  exports. Backward compatibility is fully preserved for callers invoking `entries()` or `summary()`
  without date bounds.

### ADR-005: Refuse unreadable ledgers and replace backups atomically
- **Date**: 2026-10-29
- **Status**: Accepted
- **Context**: A Reforge review of the storage layer found that an unreadable ledger was treated as
  an empty one, so a later write could replace it, and that the backup was copied in place, so a
  crash during that copy could destroy the last good backup.
- **Decision**: `_load` raises the Error/Why/Fix triad when the ledger cannot be read and no
  readable backup exists; it never returns an empty list for that case. A backup is copied to a
  unique temporary file in the ledger directory, fsynced, and moved over `.bak` with `os.replace`,
  keeping the previous backup when the copy or replace fails.
- **Consequences**: A permissions or I/O failure leaves the ledger and backup untouched and asks the
  operator to repair access. A failed backup refresh still prints one `[WARN]` and the ledger write
  continues, as ADR-002 requires. The JSON schema, lock protocol and backup filename are unchanged.

## Licensing migration (v0.1.0-agpl)

- New versions use the Aegean License 1.1 (AL-1.1); versions up to and including `v0.1.0-agpl` remain under GNU AGPL-3.0.
- Rights holder: AegeanWorks; commercial use under ACL-1.0.
- Counsel review of the 1.1 texts remains pending.

## License notice cleanup (2026-10-26)

- The license-history notes were removed from README.md and COMMERCIAL.md: the project is offered only under the Aegean License 1.1 (AL-1.1), with commercial use under ACL-1.0.

## License text cleanup (2026-10-29)

- The AL-1.1 texts no longer name GNU AGPL-3.0 inside the earlier-license and compatibility clauses; Section 10.3 still preserves earlier licenses generically. `LICENSE` and `LICENSES/LicenseRef-AL-1.1.txt` remain byte-identical.

### ADR-006: Treat a lock-creation sharing violation as contention
- **Date**: 2026-11-03
- **Status**: Accepted
- **Context**: A full-gate run lost one of eight concurrent entries with
  `Could not create tally.json.lock: Permission denied`. On Windows, two writers
  racing to create the advisory `.lock` with `open("x")` can surface the collision
  as `PermissionError` instead of `FileExistsError`, and `_lock` treated that as a
  fatal error instead of waiting for the holder.
- **Decision**: `_lock` retries on `PermissionError` exactly like `FileExistsError`
  when the lock file exists; when no lock file exists it still fails at once with
  the Error/Why/Fix triad. The 3-second wait, 30-second stale-lock break, JSON
  schema and backup protocol are unchanged.
- **Consequences**: Concurrent writers stop losing entries to a transient sharing
  violation, while a genuine permission failure (read-only folder, no lock present)
  keeps its immediate `Could not create` report.

### ADR-007: `summary --category` parity with `list`
- **Date**: 2026-11-04
- **Status**: Accepted
- **Context**: `list` accepted `--category` but `summary` rejected it with exit 2,
  so a monthly food total required listing then adding by hand. History shows
  date/month filtering landed for both commands together; category was missed.
- **Decision**: Add `--category/-c` to `summary`, normalized like `list`, threaded
  as `Ledger.summary(..., category=None)` and `Ledger.total(..., category=None)`
  via the existing `entries(category=...)` path. The stored schema is unchanged.
- **Consequences**: `tally summary --category food --month 2026-10` totals one
  label for a period. Unfiltered calls return the same totals as before.

### ADR-008: Strict ledger records and plain-decimal amounts
- **Date**: 2026-11-04
- **Status**: Accepted
- **Context**: An audit proved `Expense.from_dict` accepted empty or overlong
  categories, overlong notes, non-string fields and non-ISO dates (e.g.
  `spent_on: "not-a-date"` loaded silently and broke chronological sort), plus
  duplicate ids, while `parse_amount("1e3")` parsed as $1000 via `Decimal`.
- **Decision**: `from_dict` requires string category/note/spent_on, a non-empty
  category within 40 chars, a note within 200 chars, and an ISO-8601 date, and
  `_decode` refuses duplicate ids; `parse_amount` rejects any `e`/`E` exponent
  with the Error/Why/Fix triad. Bad hand-edits fail at load with a restore hint.
- **Consequences**: Hand-edited ledgers fail loudly instead of totaling wrongly.
  All ledgers written by prior releases already satisfy the rules, so no
  migration is needed.

### ADR-009: Integer ids and amounts are structure, not coercion
- **Date**: 2026-11-14
- **Status**: Accepted
- **Context**: A Reforge audit of the strict-record wave found that
  `Expense.from_dict` still coerced `id` and `amount_cents` through `int()`:
  a hand-edited `amount_cents: 10.99` loaded silently as 10 cents, and a JSON
  `true` became id 1. ADR-008's goal is refusing records that could corrupt
  totals, but the new string guards skipped these two fields.
- **Decision**: `from_dict` requires `id` and `amount_cents` to be JSON
  integers (bool refused explicitly); a float or boolean raises the existing
  malformed-record Error/Why/Fix triad. The stored schema is unchanged.
- **Consequences**: Fractional-cent hand edits fail loudly instead of silently
  losing cents. Ledgers written by tally always hold JSON integers, so no
  migration is needed.

### ADR-010: Canonical date strings and plain-decimal amounts only
- **Date**: 2026-11-14
- **Status**: Accepted
- **Context**: Verifying the unpushed delta against real ledgers showed that
  `date.fromisoformat` (lenient since Python 3.11) accepted hand-edited dates
  such as `20261101` and `2026-11-01T10:30`, which then missed `--month` string
  bounds and sorted after every padded date of the same year, and that
  `parse_amount` still accepted Decimal's underscore literals (`1_000` as
  $1000), a sibling of the scientific-notation case ADR-008 rejected.
- **Decision**: `from_dict` requires `spent_on` to equal the canonical
  `date.fromisoformat(...).isoformat()` form, with its own Error/Why/Fix triad,
  and `parse_amount` refuses `_` alongside `e`/`E`. The stored schema and the
  `YYYY-MM-DD` writer path are unchanged.
- **Consequences**: Only dates the tool itself writes can load, so month
  filtering and chronological sorting cannot be broken by a hand edit; amounts
  are plain decimals only. Previously written ledgers all hold canonical dates,
  so no migration is needed.
