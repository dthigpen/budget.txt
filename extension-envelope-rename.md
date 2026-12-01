# Extension: renaming an envelope

**Status:** implemented in the reference web app; proposed for the core
specification (`SPEC.md` rules 56–57, and `formerly` in the `envelope` keyword
list). It adds one keyword to an existing definition, not a new verb.

**Why it matters.** Names are identity in budget.txt. An envelope's name is what
every record refers to, what `close` ends, and what reports group by. A household
renames categories constantly (`car` → `car-repairs`, `misc` → `household`,
`food` → `groceries`), and today there is no way to do it that keeps the
envelope's history:

- **Edit every historical line** — destroys the record of what actually
  happened, and turns one rename into a mass delete-plus-add in any line-based
  merge.
- **Close, then define a new name** — splits one envelope into two unrelated
  lifetimes: the balance must be zeroed first, properties do not inherit across
  the boundary, and trends/history fragment.
- **Do nothing** — categories ossify, because renaming costs too much.

This proposal makes a rename one dated line that preserves identity.

---

## 1. The mechanism

`formerly=OLD` on an `envelope` definition:

```text
2026-06-01 envelope food formerly=groceries
2026-06-01 envelope food formerly=groceries budget=700.00 note="Renamed when we split dining out"
```

Read it as: *from this date, the envelope that was called `groceries` is called
`food`.* It is a **definition**, not an event, because it describes what the
entity is called from this date onward — and definitions already carry the
inheritance and clearing rules we want.

### Why not a `rename` verb

A new verb is the obvious alternative, and it is worse for one concrete reason:
**what an older tool does with it.**

| | `formerly=OLD` (keyword) | `rename envelope OLD NEW` (verb) |
|---|---|---|
| Tool that does not implement it | Sees a normal `envelope NEW` definition and keeps `OLD` open. It parses every subsequent record, and treats the envelope as two — degraded but valid. | Reports an unsupported record (figures marked incomplete from that date) and then fails on every subsequent `spend NEW`: *"envelope NEW is not defined"*. |
| Core surface | One keyword on an existing verb | A new verb with its own positional grammar |
| Forward/backward compatibility | Additive, preserved by rule | Requires explicit version support |

The keyword form fails *softly*: the worst case is a tool that shows two
envelopes instead of one, not a tool that cannot read the rest of the file.

Naming alternatives considered: `renamed-from=` (explicit but long),
`was=` (too terse to read in a spec), `alias=` (wrong — it implies both names
stay valid, which they must not). **`formerly=`** is short, plain, and reads as a
sentence: `envelope food formerly=groceries`.

## 2. Semantics (normative)

1. `DATE envelope NEW formerly=OLD` renames `OLD`'s **active lifetime** to `NEW`,
   effective from `DATE`.
2. It is **not** a close and **not** a new lifetime. The available balance, the
   properties in force, the definition history and every existing event belong to
   the same envelope afterwards. Nothing needs a zero balance.
3. `OLD` must be active on `DATE` (defined, not closed). Otherwise it is an
   error: `cannot rename "groceries": no active envelope with that name`.
4. `NEW` must not be an active envelope, and must not have been an earlier
   lifetime either. Reusing a closed name would give one name two unrelated
   histories, so it is an error: `"food" was closed on 2026-03-01; a rename
   cannot reuse the name`.
5. `formerly` may be combined with other properties in the same definition
   (`budget=`, `note=`, `accumulates=`), which is the point: renaming and
   restructuring happen together, in one line and one undo step. It is recorded
   as part of the envelope's name history rather than inherited as a property, and
   it is not clearable: `formerly=none` is an error, because there is nothing to
   clear (the rename already happened).
6. **Chained renames are allowed**: `A → B` then later `B → C` is one envelope
   with three names over time.
7. **On `DATE` itself, both names resolve to the same lifetime**, so records
   dated that day may use either and are unambiguous. Tools must accept both, and
   writers must use the new name. From `DATE+1` onward, using `OLD` is an error:
   `"groceries" was renamed to "food" on 2026-06-01`.
8. A rename never crosses a lifetime boundary. Defining a *new* `envelope OLD`
   after `OLD` was closed is a new lifetime, not a rename.
9. `close envelope NEW` after the rename closes the renamed envelope, exactly as
   if it had always had that name.
10. `balance` assertions, and any report, use the name valid on the date in
    question.
11. Extension metadata keyed by envelope name (`meta envelopes.<name>.…`) must be
    resolved **through the rename chain**: a lookup for `envelopes.groceries.x`
    at a date after the rename means `envelopes.food.x`, and a lookup for
    `envelopes.food.x` at a date before it means `envelopes.groceries.x`. The
    core does not need to know this; extensions do.
12. Reports that describe an envelope over time (trends, month totals, the
    definition history) stitch the chain and present it under the **current**
    name, with the earlier names listed as history. Individual records keep the
    name they were written with, because that is a fact about the past.
13. A rename is one added line, so a line-based three-way merge handles it with
    no special support — which is not true of rewriting history.

## 3. Worked example

```text
2026-01-01 envelope groceries budget=650.00
2026-02-01 allocate 2000.00
2026-02-01 assign groceries 650.00
2026-02-14 spend groceries 84.20 account=visa

2026-03-01 envelope food formerly=groceries budget=700.00

2026-03-02 assign food 700.00
2026-03-20 spend food 91.10 account=visa

2026-06-01 envelope provisions formerly=food
2026-06-02 spend provisions 40.00 account=cash
```

One envelope. Its current name is `provisions`; its balance is the sum of every
assignment and spend above; its definition history reads *groceries → food →
provisions*; a monthly report for February shows `groceries` (the name it had
then), and one for June shows `provisions`. `envelope food budget=900.00` on
2026-04-01 would have been a normal redefinition; `spend groceries 10.00` on
2026-04-01 is an error naming the rename date.

## 4. Errors and diagnostics

| Situation | Result |
|---|---|
| `formerly=X` where no active envelope `X` exists | Error, with near-name suggestions (same helper quick entry uses) |
| `formerly=X` where `X` is closed | Error naming the close date |
| `NEW` is already active | Error |
| `NEW` was a previously closed lifetime | Error naming its close date |
| Two renames of the same envelope on one date | Error (conflicting same-date definitions, already a core rule) |
| `formerly` naming the same envelope (`envelope food formerly=food`) | Error |
| Old name used after the rename date | Error naming the rename date |
| Old name used **on** the rename date | Accepted; resolved to the same lifetime |

## 5. What the app does with it

The reference app keeps the two things apart that the format keeps apart:
**identity** follows the rename (cards, reports, trends and the budget all use the
current name), while **records** keep the name they were written with, because
that is a fact about the past — an activity row for a February spend still says
"Groceries", with a muted `→ Food` marker. The name field in the envelope editor
is editable for an active envelope, the detail panel lists the name history, and
quick entry resolves a former name to the current one and says so. Those are
choices, not rules; the rules are §2. See the app's `DESIGN.md` for the
interface.

## 6. Implementation notes

- **Parser**: `formerly` joins the `envelope` keyword list; no new syntax. It is
  a name-valued property, so validate it with the existing name rules (and warn
  on non-canonical names as usual). Writing it first makes the line read as a
  sentence: `envelope food formerly=groceries budget=700.00`.
- **Model** (as implemented): an envelope is keyed by its current name, and an
  index maps every name it has ever had to the dates that name was in use, so
  lookup is date-aware (`envelopeAt(name, date)`). A definition carrying
  `formerly` re-keys the envelope and closes the old name era on the rename date;
  closing an envelope closes its name era too, so a later definition of the same
  name is unambiguously a new envelope. Diagnostics distinguish "not defined",
  "not active then" and "renamed away" (`renamed-name`).
- **Reports**: key rows by envelope identity rather than by raw name; label them
  with the name valid at the report's window.
- **Tests**: the worked example above as a fixture; each error row in §4;
  chained renames; same-day both-names resolution; metadata resolution through
  the chain; a rename followed by a close; a rename after a close (error); and
  that untouched lines are never rewritten.

## 7. Rejected alternatives

- **A `rename` verb** — see §1: it breaks older tools on every subsequent record
  rather than degrading to "two envelopes".
- **App-level rewrite of history** — kept only as an explicit, destructive opt-in
  (§5), because it destroys the record of what the envelope was called when the
  money moved, and a line-based merge cannot tell it from a mass edit.
- **Close + redefine** — the only option available today, and the reason this
  proposal exists: it splits identity and requires a zero balance.
- **`meta envelopes.<name>.renamed-from`** — renames are identity, not extension
  metadata: a tool that does not implement the convention would see a *new*
  envelope and an old one still open, which is the degraded case above, but with
  no definition to explain it. Identity belongs in the definition.
