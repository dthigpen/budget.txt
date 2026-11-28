# Extension: periods, cycles and envelope behaviour

**Status:** partly shipped. `accumulates=true` is now a core keyword on
`envelope` definitions (see `SPEC.md`) and covers the accumulation axis in §2;
everything else here — the temporal `period` values, account cycles, display
hints — remains a proposal and is deliberately unimplemented. `period` itself is
reserved: tools preserve it and report it as not applied. Nothing below changes
the core format; it is a convention for tooling, written down so it can be
implemented later without re-deriving it.

**Why it exists.** The core format records *when* an envelope was defined and
closed, what money moved in and out, and a target amount:

```text
2026-01-01 envelope groceries budget=650.00
```

`budget=650.00` has no denominator. Nothing in the file says whether that is 650
per month, per week, per year, or a one-off amount to accumulate. The core is
deliberately silent (see `SPEC.md`: recurring allocations, rollover and monthly
resets are not core semantics), and every implementation therefore guesses.
This document defines the vocabulary that removes the guess, in a way that costs
the core format nothing.

It is written to be read by whoever implements it — the rules below are the part
that is easy to get subtly wrong.

---

## 1. Three different things are all called "period"

Keeping them apart is most of the design.

| Concept | Property of | Question it answers | Where it lives |
| --- | --- | --- | --- |
| **Envelope period** | the plan | "650 of what? per what?" | `envelopes.<name>.period` |
| **Account cycle** | a payment instrument | "what is on this statement / this pay cycle?" | `accounts.<name>.close` / `.start` |
| **Reporting window** | the tool | "what am I looking at right now?" | chosen by the report, stated in the UI |

An account cycle is *not* a budget period. Comparing one envelope's monthly
target against one card's statement window is apples-to-oranges: the other card
or the checking account may have paid for part of the same envelope in the same
week. That trap is the reason this document has a "what may be compared" rule
(§6) rather than just a syntax.

## 2. Envelope behaviour: period *and* accumulation

There are two axes, and they are independent:

- **Accumulation** — does the budget reset each window, or build up? This is
  settled and in the core: `accumulates=true` marks a budget as a fund, compared
  against the available balance instead of against a window's spending.
- **Period** — over what window does a spending budget apply? This is what the
  rest of this document proposes.

Both are already computable from core records — the balance is cumulative in
budget.txt, so a fund needs nothing new *stored*; the declaration of which
comparison an envelope wants was the missing piece, and `accumulates` provides
it. What remains is the window: a tool may choose one, but it must name it, and
it cannot express "weekly" or "per statement" without this extension.

## 3. Proposed metadata (no core syntax change)

All of it goes through `meta` (dated, historical) or `!meta` (static), which are
core, already preserved by every compliant tool, and already used for exactly
this kind of hint in `SPEC.md` (`meta accounts.mastercard.cycle "19..20"`,
`!meta accounts.mastercard.icon="credit-card"`).

### 3.1 Envelope period

`period` is reserved by this extension and is not core: a tool preserves it and
reports it as not applied. (Accumulation, the other axis, *is* core, as
`accumulates=true`.) The values below are what the extension proposes. Until they
are core, a tool that does not implement them loses nothing by keeping them:

```text
2026-01-01 meta envelopes.groceries.period "month"
2026-01-01 meta envelopes.insurance.period "year"
2026-01-01 meta envelopes.food.period "week"
2026-01-01 meta envelopes.visa-bill.period "close:20"
2026-01-01 meta envelopes.holiday.period "none"
2026-01-01 meta envelopes.savings.period "none"
```

Grammar for the value (a single token, so `meta` needs no new rules):

| Value | Window |
| --- | --- |
| `month` | calendar month |
| `week` | ISO week, Monday–Sunday |
| `year` | calendar year |
| `close:N` | statement-style window: `(previous close, this close]`, closing on day `N` |
| `start:N` | pay-cycle-style window: `[start, next start)`, starting on day `N` |
| `none` | no period; the budget is judged only as a cumulative fund |

`close:N` and `start:N` are the same shape seen from either end; pick one per
envelope. `close:31` means "calendar month" with clamping, so it is not a special
case.

Because `meta` is dated, a period change is recorded rather than lost:

```text
2026-01-01 meta envelopes.food.period "month"
2026-06-01 meta envelopes.food.period "week"
```

### 3.2 Account cycles

```text
2026-01-01 meta accounts.checking.close 31
2026-01-01 meta accounts.mastercard.close 20
2026-03-01 meta accounts.mastercard.close 25
```

`close:N` for a payment instrument: the window runs from the day after the
previous close through the close day. `start:N` is the pay-cycle equivalent.

Irregular windows (an issuer that moves dates arbitrarily, a statement with a
one-off extension) can be written explicitly, one record per window:

```text
2026-02-21 meta accounts.mastercard.window "2026-02-21..2026-03-25"
```

Explicit windows take precedence over a generated rule for the dates they cover.

### 3.3 Display hints

Pure presentation, no semantics. A tool may ignore all of these:

```text
!meta envelopes.groceries.group="Living"
!meta envelopes.groceries.order=10
!meta envelopes.groceries.color="#5f8a6a"
!meta envelopes.rent.kind="fixed"
```

`kind=fixed|flexible` is the only one that hints at behaviour (a fixed cost is
predictable and mostly needs watching, not planning), and even that is advisory.

## 4. Window arithmetic (normative for implementers)

This is the part that is easy to get wrong; the rules are not optional if two
tools are to agree.

1. **Boundary shape.** `close:N` → windows are `(previous close, this close]`,
   inclusive of the close day and exclusive of the previous one. `start:N` →
   `[start, next start)`. Every date belongs to exactly one window.
2. **Clamping.** A close/start day that does not exist in a month clamps to that
   month's last day (day 31 → 28/29/30). Clamping is per month, not "sticky": a
   close of 31 in February closes on the 28th, and March closes on the 31st.
3. **Year rollover** is arithmetic on the month index, not on the year.
4. **Rule changes start a new window.** A `period`/`close`/`start` record dated
   `D` is both the start of a new window and the end of the previous one.
   Boundaries must therefore be computed **globally**: every rule-change date is
   a boundary, and every generated close is computed with the rule effective *at
   that close's own date*.
   *Worked failure mode:* generating boundaries per query (using only the rules
   in force at the queried date) produces overlapping windows
   — `2026-02-20..2026-03-25` and `2026-03-01..2026-03-25` can coexist, and a
   spend on 10 March then belongs to two windows and is double-counted. With
   global splicing the same file yields disjoint windows:
   `2026-02-20..2026-03-01`, then `2026-03-01..2026-03-25`.
5. **Precedence** when attributing a spend: account rule (explicit window, then
   generated) → envelope period → file default (a tool-level setting).
6. **Unattributable spends.** A `spend` with no `account=` cannot join an account
   cycle, and an account with no cycle configured falls back to §4.5. Tools
   should say which spends could not be attributed rather than silently dropping
   them.
7. **`none` means "no window".** A tool must not invent one for a stock-goal
   envelope; show the balance against the target and say nothing about periods.
8. **Unknown period values** are unsupported metadata: preserve them, report that
   they were not understood, and do not fall back to a guess.

## 5. What the core already gives us

Worth stating, because it is why this extension is cheap:

- **Lifetimes** already distinguish a temporary envelope from an open-ended one:
  `envelope` … `close envelope`. A holiday envelope that exists for one trip
  needs no type metadata — it has a lifetime. "Currently open" is core.
- **Cumulative balances** already make funds work, and `accumulates=true` says so;
  the money stays until it is moved or spent, with no reset and no rollover rule.
- **`account=` on `spend`** already attributes spending to a payment instrument.
- **Dated `meta`** already gives historical resolution, so a period or cycle
  change is a dated fact rather than a configuration snapshot.
- **`!options allow=` / `strict-keys`** already provide a way to declare
  extension vocabulary for conformance checking.

## 6. What may be compared with what

The reporting rule that keeps this honest:

1. **Flow vs target** (spend in the envelope's own period vs `budget=`) is only
   valid when the spend in question covers the whole period — i.e. it must not be
   filtered by payment account.
2. **Statement views** (spend funded by account X in account X's cycle) are a
   *view of activity*, not a budget comparison. A statement view may be shown
   next to a target, but the target's period must be named, and a tool should not
   present "left" for a window narrower than the envelope's period.
3. **Stock vs target** (available balance vs `budget=`) is valid regardless of
   periods and accounts, and is the right comparison for `accumulates true`.
4. When several accounts with different cycles fund one envelope, there is no
   single window. Either report per account (statement view) or pick the
   envelope's period and include all funding (flow view). Never mix.
5. Totals that sum targets across envelopes with different periods are sums of
   unlike quantities. They may be shown, but must not be labelled as a budget for
   a period ("targets total", not "monthly budget").

## 7. Core keywords

The accumulation axis shipped first, as a core keyword, because `budget=` is core
and how it is judged was otherwise undefined:

```text
2026-01-01 envelope insurance budget=1450.00 accumulates=true
```

It is a value, not a clearable property: `accumulates=false` turns it off, so
there is no sentinel and no ambiguity between "off" and "not stated".

The temporal side is still proposed, and would sit next to it:

```text
2026-01-01 envelope groceries budget=650.00 period=month
2026-01-01 envelope insurance budget=1450.00 period=year accumulates=true
```

Arguments for: the budget and its window belong on the same record; it makes the
common case readable without a metadata namespace; it gives tools something
normative to validate. Arguments against: it grows the core for something a
`meta` record can already express, and the vocabulary may still shift. If it is
added, `period` should be clearable (`period=none`) and the metadata form should
stay valid and equivalent.

## 8. Event-anchored cycles (Tier 2, needs a new verb)

"Each cycle begins when the paycheck lands" cannot be expressed by any of the
above: there is no anchor event in the core format. This needs funding/income
records, which is already the largest open item in the format review. If they
arrive, a cycle becomes "between consecutive funding events for this account",
which is more flexible than any calendar rule — and strictly more work.

## 9. Worked example and expected output

Input (verified against an implementation of §4):

```text
!options version=1.0
!options currency=USD

2026-01-01 envelope groceries budget=650.00
2026-01-01 envelope dining budget=180.00
2026-01-01 envelope fuel budget=120.00

2026-01-01 meta accounts.checking.close 31
2026-01-01 meta accounts.mastercard.close 20
2026-03-01 meta accounts.mastercard.close 25

2026-01-18 spend groceries 40.00 account=mastercard
2026-01-20 spend groceries 30.00 account=mastercard
2026-01-21 spend groceries 55.00 account=mastercard
2026-01-31 spend fuel 48.00 account=checking
2026-02-01 spend fuel 12.00 account=checking
2026-02-15 spend dining 42.00 account=mastercard
2026-02-21 spend dining 96.00 account=mastercard
2026-03-10 spend groceries 61.00 account=mastercard
2026-03-24 spend groceries 18.00 account=mastercard
2026-03-26 spend groceries 8.00 account=mastercard
```

Expected account windows and totals (each spend in exactly one window):

```text
checking   2026-01-01..2026-01-31    48.00   fuel 48.00
checking   2026-01-31..2026-02-28    12.00   fuel 12.00
mastercard 2026-01-01..2026-01-20    70.00   groceries 70.00
mastercard 2026-01-20..2026-02-20    97.00   groceries 55.00, dining 42.00
mastercard 2026-02-20..2026-03-01    96.00   dining 96.00
mastercard 2026-03-01..2026-03-25    79.00   groceries 79.00
mastercard 2026-03-25..2026-04-25     8.00   groceries 8.00
```

Note the fourth and fifth rows: the close-day change truncates the February
window at 1 March. That is the splice rule (§4.4) visible in the output, and it
is what a real statement would look like if the issuer moved the date.

## 10. Implementation notes for the web app

- **New module** `src/cycles.js`: window arithmetic (`windowForPeriod`,
  `windowForAccount`, `boundariesFor`), rule resolution from `meta`, and
  attribution of transactions to windows. Pure functions, unit-testable against
  §9.
- **Model**: expose effective `accumulates` (shipped), `period` (reserved) and
  `close`/`start` per account from the existing `meta` nodes; no new parsing.
- **Reports**: `monthReport` becomes `windowReport(model, window)`; keep a
  default window (calendar month) so nothing regresses before metadata exists.
- **UI**: replace the month switcher with a window selector when any envelope
  declares a period (otherwise keep the month, labelled as a *view*); a
  statement view per account; the distribute dialog fills to the target of the
  window it is showing; and the wording rules in §6.
- **Tests**: the §9 table as a fixture; splicing; clamping (close 31 in
  February); year rollover; precedence; unattributable spends; `none`.
- **Migration**: none. Absent metadata reproduces today's behaviour exactly.

## 11. Open questions

1. Should `close:N`/`start:N` be spelled with a colon, or should a statement
   cycle be a distinct concept from a period?
2. Should a period be clearable to "inherit the account's cycle" — and is
   inheriting from a payment instrument ever actually right?
3. Do weekly windows follow ISO weeks, or "7 days from the anchor"? A start day
   is needed for either.
4. Should explicit windows be allowed to overlap, and if so, which wins?
5. Does `budget=` mean "per period" for `accumulates=true` too (i.e. "by the end
   of each period you should have X"), or is it a single total goal? The former is
   more useful for insurance; the latter for a holiday.

## 12. Non-goals

- No change to how balances, moves, allocations or lifetimes work.
- No currency conversion.
- No automatic rollover or reset records: nothing is written when a period ends,
  because nothing in the format needs it. Windows are computed, never stored.
- No requirement for tools to implement this to be conformant. Absent metadata,
  behaviour is exactly today's.

## 13. Rejected alternatives

Recorded so they are not re-proposed.

### 13.1 Periods as envelope lifetimes (`close` right after `envelope`)

The idea: write a `close envelope X` dated at the end of each period, so the
lifetime *is* the window, and a tool infers the period from the lifetime length.

Rejected. It breaks three guarantees of the core format and still does not answer
the question:

1. **A `close` is an event, and events record the past** (`SPEC.md` overview:
   events describe what happened; definitions describe things from a date
   onward). A period is forward-looking, so it belongs on the definition, not in
   an event. Writing future closes turns the file into a plan and makes it wrong
   the moment it is written.
2. **Closing requires a zero balance.** Every period boundary would need the
   envelope emptied (spent or deallocated), which destroys exactly the carry-over
   that makes sinking funds and leftover money work. A monthly envelope would sit
   in a validation error permanently.
3. **Properties do not inherit across a close boundary.** Each period would have
   to restate `budget=` and `note=`, discarding the "change one number, keep the
   rest" property.
4. **It splits identity.** Every period becomes a new lifetime, so definition
   history, trends and per-envelope reports fragment into one fragment per
   period, and "currently open" stops meaning what it says (a lifetime with a
   future end date reads as closed).
5. **It is a data-entry treadmill** — N periods × M envelopes of future-dated
   lines per year — and it duplicates derived data into the source file, against
   design rule 49.
6. **Inference cannot carry correctness.** Lifetime length cannot distinguish a
   month from 28 days, a February from a four-week cycle, a quarter from three
   months, or a temporary envelope that happens to last a month from a recurring
   one; the guess also changes as the lifetime lengthens. A tool may *suggest* a
   period from observed allocation cadence, but never present it as fact.

### 13.2 Windows as explicit data records

The coherent version of the same instinct — no new vocabulary, no inference:

```text
2026-11-01 meta envelopes.groceries.window "2026-11-01..2026-11-30"
```

Accepted as an escape hatch for irregular windows (see §3.2) rather than as the
primary mechanism, because it is still one record per window per envelope, and
because `meta` is keyed globally rather than per lifetime, so a window written in
one lifetime leaks into the next unless it is re-written.
