# Plain Text Budget Format Specification

**Status:** Draft (pre-1.0, format version `0.1`)  
**File extension:** `.txt`  
**Encoding:** UTF-8

## Overview

This specification defines a simple, human-readable plain-text format for household envelope budgeting.

The format is designed around several principles:

- The source of truth is a plain-text file.
- The file should remain understandable without specialized software.
- Events record what happened.
- Definitions describe what things are and how they behave.
- Reports derive current or historical state from the dated record stream and applicable definitions.
- The file is intended to be manually editable.
- Events may be entered out of chronological order and can be sorted chronologically.
- The syntax should be simple enough to comfortably edit by hand.
- The core format should avoid unnecessary domain-specific complexity.
- The format should not assume USD even though USD is a common use case.
- The core syntax should be stable while allowing additional keyword vocabulary to be added by extensions.
- Tools should preserve information they do not understand when rewriting a file.

The format is a budgeting model, not a general-purpose accounting system. In particular, the core model represents money the user has brought into the budget and then assigned to envelopes, rather than physical bank or credit-account balances.

Money enters the budget through `allocate`, which increases an **unallocated pool**. Money reaches an envelope through `assign`, which moves it from that pool. Money can be returned to the pool with `unassign`, and taken out of the budget again with `deallocate`.

This specification defines both the common language and the core verb semantics. Implementations may provide additional user interfaces, reports, and extensions without changing the meaning of the core format.

## File Format

A budget file is an ordinary UTF-8 text file, conventionally using the `.txt` extension.

There is no required header, metadata section, YAML frontmatter, or wrapper syntax.

A file may contain dated records and file-level declarations.

For example:

```text
!options version=0.1
!options currency=USD
!meta ui.theme="dark"

2026-01-01 envelope groceries budget=500
2026-01-01 meta envelopes.groceries.icon "cart"

2026-09-01 allocate 2500.00
2026-09-01 assign groceries 500.00
2026-09-03 spend groceries 42.18 account=mastercard merchant="Target"
```

File-level declarations begin with `!` and apply to the file as a whole. They are not dated records.

Blank lines are permitted and have no semantic meaning.

## Line Structure

Each non-empty line is either a dated record or a file-level declaration.

A dated record has the general structure:

```text
DATE VERB POSITIONAL_ARGUMENT... KEYWORD_ARGUMENT...
```

For example:

```text
2026-09-08 spend groceries 42.18 account=mastercard merchant=Target
```

The date and verb are the first two tokens.

Positional arguments, when present, must precede all keyword arguments. Once a keyword argument is encountered, no subsequent positional argument is permitted.

Each verb defines its own required and optional positional arguments and core keyword arguments.

Keyword arguments have the form:

```text
KEY=VALUE
```

The core syntax is permissive about additional keyword arguments by default. See [Keyword Arguments](#7-keyword-arguments) and [Extensions and Additional Keywords](#extensions-and-additional-keywords).

Unknown verbs are unsupported rather than invalid: a reader must not assume it understands every verb a file may contain. See [Invalid and Unsupported Records](#invalid-and-unsupported-records).

File-level declarations begin with `!` rather than a date. The core format currently defines `!options`.

## Dates

A concrete date uses ISO-style year-month-day notation:

```text
YYYY-MM-DD
```

For example:

```text
2026-09-08
```

Dates represent the date on which an event occurred or a definition became effective, rather than the date on which the line was entered into the file.

### Date Ordering

Lines do not need to appear in chronological order.

The following is valid:

```text
2026-09-08 spend groceries 30 account=visa
2026-09-01 allocate 500.00
2026-09-01 assign groceries 500.00
2026-09-03 spend groceries 20 account=visa
```

Programs must not assume that physical file order represents chronology.

A program may provide a sorting operation that rearranges dated records according to their dates. Sorting must not otherwise change their meaning.

### Same-Date Records

Records dated the same date are not ordered relative to one another. They are applied as a set: every record on a date contributes to the state at the end of that date, and the physical order of the lines within that date never changes the result.

The sufficiency rules below follow the same principle. Within a date, the money flowing **into** a balance is applied before that date's outflows are checked:

- for the unallocated pool, `allocate` and `unassign` are inflows; `assign` and `deallocate` are outflows;
- for an envelope, `assign` and incoming `move`s are inflows; outgoing `move`s and `unassign` are outflows.

So the total leaving a balance on a date must not exceed what it held at the start of that date plus what that date puts into it. Spending is neither an inflow nor an outflow for this purpose: it is not counted, because spending is allowed to overdraw an envelope and its order relative to a same-date move is not defined.

These are valid in any line order:

```text
2026-11-01 allocate 2500.00
2026-11-01 assign housing 1400.00
2026-11-01 assign groceries 400.00
```

```text
2026-11-01 allocate 100.00
2026-11-01 assign a 100.00
2026-11-01 move a b 100.00
```

and this is invalid on that date, in any line order, because the day's assignments exceed the day's allocation:

```text
2026-11-01 allocate 100.00
2026-11-01 assign a 60.00
2026-11-01 assign b 60.00
```

A tool may report the offending date and the amount short, but must not silently reorder, partially apply, or auto-fund the records to make them valid.

## Verbs

The second token on a dated record is a verb.

The core format defines:

- `allocate` — bring money into the budgeting model, increasing the unallocated pool.
- `assign` — give money in the pool a purpose, moving it to an envelope.
- `spend` — remove money from an envelope as spending.
- `move` — transfer assigned money between envelopes.
- `unassign` — return assigned money from an envelope to the unallocated pool.
- `deallocate` — take money out of the budgeting model, decreasing the unallocated pool. It is the mirror of `allocate`.
- `envelope` — define an envelope and its properties.
- `close` — end the current lifetime of an envelope.
- `balance` — assert a derived balance: an envelope's, or the unallocated pool's.
- `note` — record human-readable information.
- `meta` — store extension metadata with historical context.

The core format also defines the file-level `!options` and `!meta` declarations.

Each verb explicitly defines its required and optional arguments and semantic behavior. Unknown verbs are unsupported, not invalid: a reader must preserve them and must not assume they are malformed.

Money verbs that name an envelope are subject-first, with the amount last: `assign ENVELOPE AMOUNT`, `spend ENVELOPE AMOUNT`, `move FROM_ENVELOPE TO_ENVELOPE AMOUNT`, `unassign ENVELOPE AMOUNT`, and `balance ENVELOPE AMOUNT`. The two verbs at the budget's boundary take only an amount, because no envelope is involved: `allocate AMOUNT` and `deallocate AMOUNT`.

Entity references must resolve to an applicable definition. Events never implicitly create entities.

### `allocate`

Brings money into the budgeting model, increasing the unallocated pool.

Syntax:

```text
DATE allocate AMOUNT [KEYWORD_ARGUMENT...]
```

Required positional arguments:

1. `AMOUNT` — a non-negative monetary amount.

Optional keyword arguments:

- `note=TEXT` — a human-readable annotation.

Example:

```text
2026-09-01 allocate 2500.00 note="Paycheck"
```

`allocate` is additive: it increases the unallocated pool by `AMOUNT`. It gives that money no purpose; `assign` is what puts it in an envelope.

Allocation is not income. The file does not record where the money came from — a paycheck, existing savings, cash, a gift, or any other real-world source the user chooses to bring within the budget's scope. Source and account tracking are outside the core model, and the program cannot verify that the money exists outside the budget. Allocation records the user's decision to include it.

Money brought in this way stays in the budget until it is `deallocate`d, whether it is assigned to an envelope or not.

An amount of zero is valid and has no effect.

Negative amounts are invalid; `allocate` never takes money out of the budget. Use `deallocate` for that.

### `assign`

Gives money in the unallocated pool a purpose, moving it to an envelope.

Syntax:

```text
DATE assign ENVELOPE AMOUNT [KEYWORD_ARGUMENT...]
```

Required positional arguments:

1. `ENVELOPE` — the name of an existing envelope.
2. `AMOUNT` — a non-negative monetary amount.

Optional keyword arguments:

- `note=TEXT` — a human-readable annotation.

Example:

```text
2026-09-01 assign groceries 500.00
```

`assign` decreases the unallocated pool by `AMOUNT` and increases the envelope's available balance by the same amount. It does not change the envelope's budget.

The pool must hold at least `AMOUNT` on the date of the assignment. An assignment that would take the pool below zero is a semantic error; it must not be accepted, warned past, or made to depend on money allocated later in the file. See [The Unallocated Pool](#the-unallocated-pool) and [Same-Date Records](#same-date-records).

An envelope must already be defined and active when referenced. An `assign` event never creates an envelope.

An amount of zero is valid and has no effect.

Negative amounts are invalid; `assign` never takes money out of an envelope. Use `unassign` for that.

### `spend`

Records money spent from an envelope.

Syntax:

```text
DATE spend ENVELOPE AMOUNT [KEYWORD_ARGUMENT...]
```

Required positional arguments:

1. `ENVELOPE` — the name of an existing envelope.
2. `AMOUNT` — a non-negative monetary amount.

Optional keyword arguments:

- `account=TEXT` — the payment account or payment source used for the spending.
- `merchant=TEXT` — the merchant associated with the purchase.
- `note=TEXT` — a human-readable annotation.

Example:

```text
2026-09-03 spend groceries 63.42 account=mastercard merchant="Target"
```

The `account` keyword is optional because the core budget model does not require payment accounts to be tracked.

`merchant` is optional structured metadata that identifies the payee or source. It may be useful for report grouping. It is not required, and `note` is free-form text that is never treated as grouping data.

If `account` is supplied, it is a free-form string identifying the payment source used for the spending. This may represent credit cards, checking accounts, cash, or other payment sources.

`spend` decreases the envelope's available balance by the specified amount. It does not change the envelope's budget.

A spend may result in a negative envelope balance. This is a valid state and is not a validation error.

A spend event does not directly modify an account balance or record payment of a credit-card statement. Reports may use the account reference to analyze spending patterns and funding requirements.

An envelope must already be defined and active when referenced. A `spend` event never creates an envelope.

`spend` does not affect the unallocated pool.

An amount of zero is valid and has no effect.

Negative amounts are invalid; `spend` is never used to add money to an envelope. A refund or reimbursement is money re-entering the budget, and is recorded with `allocate` and `assign` (see [Refunds](#refunds)), never with a negative `spend`.

Split purchases are represented by multiple `spend` events.

### `move`

Transfers available money from one envelope to another.

Syntax:

```text
DATE move FROM_ENVELOPE TO_ENVELOPE AMOUNT [KEYWORD_ARGUMENT...]
```

Required positional arguments:

1. `FROM_ENVELOPE` — the name of an existing source envelope.
2. `TO_ENVELOPE` — the name of an existing destination envelope.
3. `AMOUNT` — a non-negative monetary amount.

Optional keyword arguments:

- `note=TEXT` — a human-readable annotation.

Example:

```text
2026-09-08 move groceries dining 50
```

`move` decreases the source envelope's available balance and increases the destination envelope's available balance by the same amount.

A `move` does not change either envelope's budget, and it never involves the unallocated pool.

The source envelope must hold at least `AMOUNT` on the date of the move, counting that date's assignments and incoming moves (see [Same-Date Records](#same-date-records)). A move never takes the source envelope below zero, and it must not be used to carry a deficit from one envelope to another. An overspent envelope is covered by assigning money to it, either from the pool or by a move out of an envelope that holds the funds.

Both envelopes must already be defined and active when referenced. A `move` event never creates an envelope.

The source and destination envelopes must be distinct.

An amount of zero is valid and has no effect.

Negative amounts are invalid; `move` is never used to reverse the direction of a transfer.

### `deallocate`

Takes money out of the budgeting model, decreasing the unallocated pool.

Syntax:

```text
DATE deallocate AMOUNT [KEYWORD_ARGUMENT...]
```

Required positional arguments:

1. `AMOUNT` — a non-negative monetary amount.

Optional keyword arguments:

- `note=TEXT` — a human-readable annotation.

Example:

```text
2026-09-30 deallocate 250.00 note="Returned to savings outside the budget"
```

`deallocate` is the mirror of `allocate`: it decreases the unallocated pool by `AMOUNT`, and that money is no longer within the budget's scope. It is not spending; the money was never assigned a purpose, or was returned to the pool first with `unassign`.

The pool must hold at least `AMOUNT` on the date of the deallocation. A deallocation that would take the pool below zero is a semantic error.

An amount of zero is valid and has no effect.

Negative amounts are invalid; `deallocate` never adds money to the budget. Use `allocate` for that.

### `unassign`

Returns assigned money from an envelope to the unallocated pool.

Syntax:

```text
DATE unassign ENVELOPE AMOUNT [KEYWORD_ARGUMENT...]
```

Required positional arguments:

1. `ENVELOPE` — the name of an existing envelope.
2. `AMOUNT` — a non-negative monetary amount.

Optional keyword arguments:

- `note=TEXT` — a human-readable annotation.

Example:

```text
2026-09-30 unassign vacation 250.00 note="Not going away this year after all"
```

`unassign` decreases the envelope's available balance by `AMOUNT` and increases the unallocated pool by the same amount. The money stays within the budgeting model; it is simply no longer assigned to that envelope, and can be assigned again or left in the pool.

It is neither spending nor a withdrawal. Nothing leaves the budget; use `deallocate` for that.

The envelope must hold at least `AMOUNT` on the date of the unassignment, counting that date's assignments and incoming moves (see [Same-Date Records](#same-date-records)). Unassigning more than the envelope holds is a semantic error; an overspent envelope is covered by assigning money to it.

The envelope must already be defined and active when referenced. An `unassign` event never creates an envelope.

`unassign` is the natural way to empty an envelope before closing it.

An amount of zero is valid and has no effect.

Negative amounts are invalid; `unassign` never assigns money to an envelope. Use `assign` for that.

### `envelope`

Defines an envelope and its properties.

Syntax:

```text
DATE envelope NAME [KEYWORD_ARGUMENT...]
```

Required positional arguments:

1. `NAME` — the name of the envelope.

Core keyword arguments:

- `budget=AMOUNT` — the amount planned for the envelope.
- `accumulates=BOOLEAN` — `true` marks the budget as a fund: money builds up here
  rather than being spent down each window, so the figure to compare the budget
  against is the available balance. `false` (the default) is an ordinary spending
  budget. The value is exactly `true` or `false`; a tool must not accept other
  spellings, and this is a value rather than a clearable property.
- `formerly=NAME` — the envelope was called `NAME` until this date. The
  definition renames that envelope's active lifetime rather than starting a new
  one, so the available balance, the properties in force and the whole history
  stay with the envelope. `NAME` must be an active envelope on this date, and the
  new name must never have been used before. The old name stays valid through the
  rename date itself (both names then refer to the same envelope) and is invalid
  after it. This is a value, not a clearable property.
- `note=TEXT` — a human-readable annotation.

Example:

```text
2026-01-01 envelope groceries budget=450
2026-01-01 envelope insurance budget=1450.00 accumulates=true
2026-06-01 envelope food formerly=groceries budget=500.00
```

An envelope definition establishes that the named envelope exists and describes its properties. It does not assign money to the envelope and does not change the unallocated pool.

An envelope may be defined without a budget:

```text
2026-01-01 envelope vacation
```

A budget amount must be non-negative. A budget amount of zero is valid.

A budget carries no period by default. Nothing in the file says whether `450` is
per month, per week, per year or a one-off amount to accumulate, and tools must
not assume one: a report may choose a window, but it must say which window it used
rather than presenting the budget as inherently periodic.

What the file can say is that a budget accumulates:

```text
2026-01-01 envelope savings budget=2000.00 accumulates=true
2026-06-01 envelope savings accumulates=false
```

A rename is one definition, not a new lifetime: `formerly` names the envelope's
previous name, and the envelope keeps its balance, its properties and its
history. Chained renames are allowed (`A` to `B` to `C`), a rename cannot reuse a
name that has been used before, and a closed envelope cannot be renamed — a
lifetime that has ended is history.

A fund's budget is compared against the available balance, which carries over
indefinitely. An ordinary budget is compared against spending in the window the
report chose. `period` is reserved for the period extension (see
`extension-periods.md`); a tool that does not implement it must preserve the
keyword and report it as not applied, and must not let it change any figure.

The `budget` and `note` properties are the clearable optional properties in the initial version. An unquoted `none` clears a clearable property. An omitted property keeps inheriting its previous applicable value; a cleared property stops being inherited. For a text-valued property, quoted `"none"` is the literal text `none`. For the numeric `budget`, quoted `"none"` is a validation error. `none` is not a general null value and has no meaning for record-level keywords.

```text
2026-01-01 envelope groceries budget=400.00 note="Weekly grocery spending"
2026-11-01 envelope groceries budget=none
2026-11-01 envelope groceries note="none"
```

An envelope may be redefined by adding another `envelope` line for the same active lifetime. A later definition changes only the properties explicitly supplied by that definition. Properties not supplied inherit their values from the previous applicable definition.

Redefining an envelope does not change its available balance.

Two definitions of the same entity on the same date must not conflict. Non-conflicting same-date property updates merge: the resulting definition carries the union of the supplied properties. Conflicting values for the same property on the same date are invalid. Physical line order must never decide between them.

### `close`

Ends the current lifetime of an envelope.

Syntax:

```text
DATE close envelope NAME [KEYWORD_ARGUMENT...]
```

Required positional arguments:

1. `envelope` — the literal word `envelope`.
2. `NAME` — the name of an existing envelope.

Optional keyword arguments:

- `note=TEXT` — a human-readable annotation.

Example:

```text
2026-09-30 close envelope vacation
```

A `close` dated `D` is effective at the end of day `D`. An envelope is active from the start of its definition date through the whole of its closing date, so every record dated `D` still applies to the existing lifetime, including the close itself. The envelope's available balance must be zero at the end of `D`; `unassign` is the natural way to empty it, because the money stays in the budget and can be assigned elsewhere.

A new lifetime with the same name may begin no earlier than `D+1`. A close and a redefinition of the same envelope on the same date are invalid. This is date granularity, not timestamps: physical line order never determines lifecycle or event ordering.

Closing an envelope does not delete the envelope or its history. The closed lifetime remains available for historical interpretation and reporting, but it is no longer active.

A closed envelope cannot be referenced by `assign`, `spend`, `move`, or `unassign` after its closing date.

A later `envelope` definition using the same name begins a new lifetime rather than reopening the previous one.

Properties do not inherit across a close boundary.

For example:

```text
2026-01-01 envelope vacation budget=1000
2026-09-30 unassign vacation 250.00
2026-09-30 close envelope vacation
2027-01-01 envelope vacation budget=1500
```

The first `vacation` lifetime and the second `vacation` lifetime are separate. Closing itself does not change the available balance.

### `balance`

Asserts a derived balance at the end of a date: an envelope's available balance, or the unallocated pool.

Syntax:

```text
DATE balance ENVELOPE AMOUNT [KEYWORD_ARGUMENT...]
DATE balance unassigned AMOUNT [KEYWORD_ARGUMENT...]
```

Required positional arguments:

1. `ENVELOPE` — the name of an envelope, or the reserved word `unassigned` for the unallocated pool.
2. `AMOUNT` — the expected balance.

Optional keyword arguments:

- `note=TEXT` — a human-readable annotation.

Example:

```text
2026-09-30 balance entertainment -50.00
2026-09-30 balance unassigned 550.00
```

The assertion succeeds when the derived balance at the end of `DATE` equals `AMOUNT`.

A `balance` assertion changes nothing.

The envelope, or the pool, must exist by the date being asserted. A balance assertion never creates an envelope.

The asserted amount may be negative, because envelope balances may be negative. The unallocated pool cannot be negative, so a negative pool assertion always fails.

`unassigned` is a reserved word and is never an envelope name.

A failed assertion is reported separately from file validation errors.

### `note`

Records human-readable prose in the event log.

Syntax:

```text
DATE note TEXT
```

`note` is a special free-form record. Everything after the `note` verb through the end of the line is the note body. The body is consumed as literal text and is never tokenized into positional or keyword arguments.

Leading and trailing whitespace is trimmed from the body. Internal whitespace is preserved exactly as written. An empty note body is invalid.

Quotation marks in the body are ordinary text. They are not delimiters: the writer must not strip, add, or unescape quotes in a note body.

Example:

```text
2026-09-08 note Started tracking credit card funding
2026-09-08 note Bought "extra" groceries
```

A standalone `note` has no effect on financial state, definitions, or configuration.

A standalone `note` is an independent dated record. To annotate a specific record directly, use the core `note=TEXT` keyword where that verb supports it. A `note` record is prose; it is not grouping data. See also [`merchant`](#spend) for structured report grouping.

### `meta`

Stores extension metadata with historical context.

Syntax:

```text
DATE meta KEY VALUE
```

Required positional arguments:

1. `KEY` — a namespaced key identifying the metadata.
2. `VALUE` — the metadata value.

`meta` requires exactly one key and one value. It accepts no keyword arguments at all; a `meta` record must not carry `note=` or any other keyword.

The value is a single token under the ordinary tokenizer. It must be quoted when it contains whitespace or `=`.

Example:

```text
2026-01-01 meta envelopes.groceries.icon "cart"
2026-01-01 meta envelopes.groceries.color "#5f8a6a"
2026-06-01 meta envelopes.groceries.color "#4e7fa3"
2026-01-01 meta ui.rule "a=b"
```

An unquoted value that the tokenizer would interpret as a keyword argument, such as `a=b`, is a missing-value error. Such a record is reported as missing its required value, with a diagnostic explaining that the value must be quoted.

`meta` stores opaque key-value data intended for use by extensions. The core format does not interpret the meaning of specific keys or values.

Keys support hierarchical namespacing using periods. For example:

- `envelopes.groceries.icon` — a display hint scoped to a specific envelope
- `envelopes.groceries.group` — a grouping hint for a user interface
- `ui.theme` — global configuration

The exact semantics of any particular key or namespace are defined by the applicable extension. An implementation may understand the extension, preserve it without interpreting it, or report that the extension is unsupported.

`meta` is a dated record and participates in historical interpretation. A later `meta` record with the same key overrides the previous value for dates on or after the later record's date.

For example:

```text
2026-01-01 meta envelopes.groceries.color "#5f8a6a"
2026-06-01 meta envelopes.groceries.color "#4e7fa3"
```

means the colour is the first value before June 1 and the second beginning June 1.

A `meta` record has no effect on financial state, envelope balances, or core definitions.

### `options`

`options` is a file-level declaration rather than a dated verb.

Syntax:

```text
!options [KEYWORD_ARGUMENT...]
```

Examples:

```text
!options version=0.1
!options currency=USD
!options strict-keys=true
```

Options configure how the file is interpreted. They do not record financial events, define entities, or change envelope balances.

Options apply to the entire file regardless of their physical position.

The `version` option identifies the version of the file format used by the file. A version token is strictly `MAJOR.MINOR`, for example `0.1`. Tokens such as `0`, `v0.1`, and `0.1.0` are invalid. An absent version means version `0.1`, the current version. Newly generated files should declare the version explicitly.

The format is **pre-1.0**: `0.x` versions are drafts that may still change shape, and `1.0` is reserved for the first version intended to be stable. Until then an incompatible change takes the next minor version (`0.2`, `0.3`, …), and a tool must report a version it does not implement rather than guessing at it.

Earlier drafts of this specification used the number `1.0` with a different verb grammar (amount-first money verbs, and `allocate ENVELOPE AMOUNT`). A file written against one of those drafts declares a version this specification does not describe, so it is reported as unsupported — and in practice it also fails loudly record by record, which is why no such file can be silently misread.

A well-formed but different version, such as `1.1` or `2.0`, is unsupported rather than invalid. An implementation that does not support the declared version must report it and treat derived figures as incomplete; it must not present them as authoritative. See [Invalid and Unsupported Records](#invalid-and-unsupported-records).

The `currency` option declares the file's single currency. Every monetary amount in the file — budgets, all money verbs, and balance assertions — is expressed in that currency. Cross-currency conversion is out of scope. An unknown or missing currency is unsupported: an implementation must never guess a precision such as two decimal places.

Singleton options such as `version` and `currency` may appear more than once only if the values are identical. Identical duplicates are harmless. Conflicting values are invalid and must never be resolved as "last wins". The same rule applies to duplicate file-level `!meta` keys that carry different values.

The `strict-keys` option enables strict keyword validation. When it is not enabled, additional keyword arguments are accepted and must be preserved by tools even when those tools do not understand their semantics.

When `strict-keys=true`, a keyword is valid only if it is defined by the core format or explicitly declared as additional vocabulary using `allow`.

For example:

```text
!options strict-keys=true
!options allow=envelope.category
```

Unknown options are invalid.

### `meta` (file-level)

`!meta` is a file-level declaration for static metadata that does not change over time.

Syntax:

```text
!meta KEY=VALUE
```

Examples:

```text
!meta ui.theme="dark"
!meta ui.accent="#ff0000"
!meta envelopes.groceries.icon="cart"
```

File-level `!meta` stores static metadata intended for use by extensions. Unlike the dated `meta` verb, file-level `!meta` does not participate in historical interpretation and cannot be redefined over time.

File-level `!meta` is appropriate for metadata that applies globally to the file or to an entity regardless of date, such as UI preferences, display colours, or other static configuration. The core format does not interpret these keys; the examples above are conventions a user interface may adopt.

The core format does not interpret the meaning of specific keys or values. Extensions define the semantics of particular keys and namespaces.

File-level `!meta` applies to the entire file regardless of its physical position.

## Positional Arguments

Positional arguments are separated by whitespace and interpreted according to the order specified by the verb's schema.

For example:

```text
2026-09-08 spend groceries 42.18 account=mastercard
```

has positional arguments:

```text
groceries
42.18
```

and the keyword argument:

```text
account=mastercard
```

Positional arguments always precede keyword arguments.

Positional arguments are intended for information that is fundamental to the operation represented by the verb. Optional or contextual information should generally be represented using keyword arguments.

The number, order, and meaning of positional arguments are part of a verb's syntax.

Unknown additional positional arguments are invalid unless explicitly supported by an extension or future format version.

## Keyword Arguments

Keyword arguments have the form:

```text
KEY=VALUE
```

and must appear after all positional arguments.

Core keyword arguments are defined by the verb that accepts them. Examples include:

```text
account=mastercard
merchant="Whole Foods Market"
budget=500
note="Replacement filter"
```

The core format is permissive about additional keyword arguments by default.

For example, this is valid in normal mode:

```text
2026-09-03 spend groceries 63.42 account=visa category=food
```

`category` is not part of the core `spend` schema, but it is accepted as additional vocabulary.

A tool that does not understand an additional keyword may preserve it as opaque data without interpreting it.

Tools that modify or rewrite a budget file must preserve keyword arguments they do not understand, including their values, unless the user explicitly requests their removal.

### Extensions and Additional Keywords

Additional keyword vocabulary may be used without changing the core grammar.

A file may declare additional vocabulary using the file-level `allow` option:

```text
!options allow=envelope.category
```

The name before the period identifies the verb and the name after the period identifies the additional keyword.

For example:

```text
!options allow=envelope.category

2026-01-01 envelope groceries category=food
```

declares `category` as additional vocabulary for `envelope`.

An `allow` declaration does not itself define the semantics of the keyword. An implementation may understand the extension, preserve it without interpreting it, or report that the extension is unsupported.

In permissive mode, an undeclared additional keyword is still accepted.

When `!options strict-keys=true` is present, a keyword must either be defined by the core format or explicitly declared with `allow`.

Additional keyword declarations are verb-specific. Declaring:

```text
!options allow=envelope.category
```

does not make `category` valid on `spend`.

Extensions must not redefine the meaning of core verbs, positional arguments, or core keyword arguments.

Keyword names are case-sensitive unless otherwise specified by the applicable schema.

## Whitespace

Whitespace separates tokens.

Multiple consecutive whitespace characters are equivalent to a single separator outside quoted strings.

For example:

```text
2026-09-08 spend groceries 42.18 account=mastercard
```

and:

```text
2026-09-08   spend   groceries   42.18   account=mastercard
```

have the same meaning.

Whitespace inside a quoted value is preserved.

## Quoting

Values that contain whitespace may be enclosed in double quotes:

```text
merchant="Whole Foods Market"
```

Without quoting, whitespace separates tokens.

Quoting is optional when a value does not require it:

```text
merchant=Target
```

and:

```text
merchant="Target"
```

represent the same string value.

### Escaping

Within a quoted value, a literal double quote is escaped with a backslash, and a literal backslash is escaped as `\\`:

```text
merchant="Bob's \"Market\""
```

A writer quotes a value only when required. A value requires quoting when it contains whitespace, a double quote `"`, an equals sign `=`, or a backslash `\`, or when it would otherwise be ambiguous under the tokenizer (for example a leading `!` or `#`). Values that do not require quoting are written unquoted.

The complete lexical grammar may define additional escape sequences. An implementation must not invent incompatible escape semantics.

## Names

Names identify envelopes.

Names are whitespace-delimited values and therefore cannot contain unquoted whitespace.

The canonical naming convention is kebab-case: lowercase words separated by single hyphens.

Examples:

```text
groceries
car-repairs
christmas-gifts
home-maintenance
emergency-fund
```

Kebab-case provides readable multi-word names without requiring quoting or introducing a programming-language-specific naming convention.

Names may contain Unicode characters. For example:

```text
épicerie
旅行
путешествия
```

may be used as names.

A canonical name must not begin or end with a hyphen, and consecutive hyphens are not part of canonical kebab-case names.

Names are case-sensitive.

An envelope name must not be ambiguous with other syntax. A name:

- cannot contain whitespace or `=`;
- cannot begin or end with a quotation mark;
- cannot be a date or a plain number;
- cannot be the sentinel `none`; and
- cannot be the reserved word `unassigned`, which names the unallocated pool in assertions.

Canonical names remain lowercase kebab-case. A non-canonical but unambiguous name is reported as a warning, not an error.

Names may contain Unicode. Unicode normalization is deliberately deferred for the initial version: names are compared as exact code-point sequences, with no silent normalization. Tools must never write a normalised variant of a name that is already present in the file.

The complete lexical grammar will define the exact set of characters permitted in unquoted names. Names used in syntactic positions must not be confused with keywords or other reserved syntax.

## Money

Money values are exact decimal quantities rather than binary floating-point values.

A basic monetary value may be represented as:

```text
42.18
```

An ordinary money amount uses exactly the grammar `[0-9]+(\.[0-9]+)?`.

Valid amounts include `42`, `42.5`, `42.50`, `0.00`, and `001`. Invalid amounts include `1.`, `.5`, `+1`, `-1`, `1,000`, and `1e3`.

`balance` is the single documented exception to the no-sign rule: its assertion value may have a leading `-`, because it asserts the envelope's resulting balance rather than an ordinary operation amount.

Amounts are represented and compared exactly. Over-precision is rejected rather than rounded.

### Currency

The file has one currency, declared by `!options currency=...`. That single currency covers budgets, all money verbs, and balance assertions. Cross-currency conversion is out of scope.

A `currency=` keyword on a money verb is recognised and must equal the file currency. Any other value is a validation error and must not be silently preserved. A `currency=` keyword on an `envelope` definition is rejected outright.

An unknown currency code, or a missing currency, is unsupported: it cannot be validated, and an implementation must never guess a precision such as two decimal places. An implementation may still display figures using the file's own observed decimal scale, provided it flags them as not validated.

### Currency Precision

Currency precision is normative. It follows ISO 4217 minor units: for example USD uses two decimal places, JPY zero, and some currencies three.

Amounts are represented and calculated as exact decimal values (for example, in minor units or another exact decimal representation), never through binary floating-point arithmetic. An amount with more fractional digits than the currency permits is rejected, not rounded. Writers emit amounts at exactly the currency's precision: `42.50`, not `42.5`, and `1.00`, not `001`.

There is no generic `precision=` option. An implementation must not add one.

### Negative Amounts

Ordinary money-changing verbs use non-negative amounts.

For example:

```text
2026-09-08 assign groceries 100
```

is valid.

This is invalid:

```text
2026-09-08 assign groceries -100
```

A negative value must not be interpreted as reversing the meaning of the verb.

Likewise:

```text
2026-09-08 spend groceries -100
```

is invalid rather than meaning "add $100 to groceries". A refund is recorded by bringing the money back into the budget and assigning it (see [Refunds](#refunds)), not by a negative `spend`.

A zero amount is valid and has no effect. A writer may omit zero-value records it generates, but must preserve existing zero records during an ordinary save.

If a future operation needs to represent a reversal, correction, withdrawal, or other opposite-direction operation, it should have an explicit semantic representation rather than relying on negative amounts. `unassign` and `deallocate` are the explicit opposites of `assign` and `allocate`, and `move` covers relocation.

## Currency Scope

The core format does not automatically convert between currencies.

Because the file declares exactly one currency, every monetary value in the file is in that currency, and a report never needs to combine values in different currencies. A `move` connects two envelopes that are necessarily in the same (file) currency.

Currency conversion is out of scope for the core format. If it is ever supported, it should be an explicit higher-level feature with clearly defined conversion rules. The core data model must remain usable without exchange-rate infrastructure.

---

## Comments and Notes

The core format does not currently define a separate comment syntax.

Human-readable information can be represented by the `note` verb:

```text
2026-09-01 note September budget
```

A standalone `note` is a dated record and participates in sorting, but it does not affect financial state.

Specific records may also carry the core `note=TEXT` keyword:

```text
2026-09-08 spend groceries 42.18 account=visa note="Cleaning supplies"
```

A `note=` value is metadata belonging to the record on which it appears. It does not alter the semantics of the event or definition.

If a future version adds comments that are ignored by the parser, those comments must remain semantically distinct from `note` records.

## Blank Lines

Blank lines are permitted and have no semantic meaning.

They may be used to make the file easier for humans to read:

```text
2026-09-01 allocate 2500.00
2026-09-01 assign groceries 500.00
2026-09-01 assign dining 150.00

2026-09-03 spend groceries 42.18 account=mastercard
2026-09-04 spend dining 20.00 account=visa
```

A program may remove blank lines when sorting or formatting the file.

Removing or adding blank lines must not change the meaning of the file.

---

## File Ordering and Sorting

Physical file order is not semantically significant for dated records.

The date on each line determines its chronological position.

Records with the same date are unordered unless a verb explicitly defines an ordering requirement.

For state-changing events, all applicable events on a date contribute to the state for that date regardless of their physical order.

For example:

```text
2026-09-30 spend entertainment 50
2026-09-30 assign entertainment 100
```

has the same resulting balances as:

```text
2026-09-30 assign entertainment 100
2026-09-30 spend entertainment 50
```

Assertions observe the state at the end of their specified date and therefore include all applicable definitions and state-changing events dated on or before that date.

Physical line order must not create an implicit before/after relationship between records on the same date.

If a future verb requires ordering within a date, that verb must explicitly define its own ordering semantics.

Sorting a file by date, while preserving the contents of each record, must not change its meaning.

File-level declarations beginning with `!` are not part of dated record ordering. They apply to the entire file regardless of physical position.

## Editing

Budget files are ordinary editable text files. The format is not append-only.

Users may add, edit, delete, correct, or reorder records.

Events may be entered out of chronological order. Their dates determine their interpretation.

Tools may sort or format the file, provided they do not otherwise change its meaning.

When editing or rewriting a file, tools must preserve information they do not understand when the syntax permits that information to be preserved.

In particular, a tool that does not understand an additional keyword must not silently remove it merely because the keyword is outside the tool's own supported vocabulary.

This preservation rule allows multiple tools with different levels of extension support to operate on the same file without destroying information belonging to other tools.

Git or another version-control system may be used separately when an audit history of edits is desired. The budget format itself does not require an append-only history.

## Writer Profile

The specification defines a preferred representation for records a tool writes. This is a writer convention; it is not a mandate to normalise an entire existing file.

- Use one space between tokens; do not align records with padding.
- Quote a token or value only when required, that is, when it contains whitespace, a double quote, `=`, or a backslash, or when it would otherwise be ambiguous (for example a leading `!` or `#`). Escape `"` and `\\` inside quoted values.
- Write amounts at exactly the currency's precision (`42.50`, not `42.5`) and without leading zeros (`1.00`, not `001`).
- Preserve the keyword order of an existing record when editing it, and append newly added keywords rather than reordering existing ones.
- Newly generated files use one trailing newline and no trailing blank lines, place `!` declarations first, and then write records in ascending date order with a stable sort.
- Tools MUST NOT re-emit or reformat records they did not edit, and must preserve unsupported content verbatim.

## Records, Events, and Definitions

A **record** is any meaningful entry in the file: definitions, operations, assertions, notes, and options. An **event** is a dated occurrence that changes budget state. Not every record is an event.

Core records fall into these categories:

- Definitions: `envelope`, `meta`.
- Events: `allocate`, `assign`, `spend`, `move`, `unassign`, `deallocate`, `close`.
- Assertions: `balance`.
- Prose: `note`.
- Configuration: `!options`, `!meta`.

### Events

Events describe something that happened and may change budgeting state.

Examples include:

```text
2026-09-01 allocate 2500.00
2026-09-01 assign groceries 500.00
2026-09-03 spend groceries 42.18 account=mastercard
2026-09-08 move groceries dining 50.00
2026-09-30 unassign dining 25.00
2026-09-30 deallocate 25.00
2026-09-30 close envelope vacation
```

### Definitions

Definitions describe entities and their properties from a particular date onward.

Examples include:

```text
2026-01-01 envelope groceries budget=500
```

Definitions are dated and historical. A later definition can change explicitly supplied properties without changing past interpretations.

The file-level `!options` and `!meta` declarations are configuration rather than events or dated definitions.

## Definition Redefinition

Definitions describe entities and their properties over time.

A later definition for an existing entity changes only the properties explicitly supplied by that definition. Properties not supplied inherit their values from the previous applicable definition within the same lifetime.

For example:

```text
2026-01-01 envelope groceries budget=450
2026-06-01 envelope groceries budget=500
```

means the effective budget is $450 before June 1 and $500 beginning June 1.

Redefining an envelope does not change its available balance.

Two definitions of the same entity on the same date must not conflict. Non-conflicting same-date property updates merge into the union of the supplied properties; conflicting values for the same property on the same date are invalid. Physical line order must not determine which conflicting definition takes effect. A close and a redefinition of the same envelope on the same date are invalid.

An entity may have multiple lifetimes. Closing an envelope ends its current lifetime. A later definition using the same name begins a new lifetime rather than reopening the previous one.

Properties do not inherit across a close boundary.

For example:

```text
2026-01-01 envelope vacation budget=1000
2026-09-30 close envelope vacation
2027-01-01 envelope vacation budget=1500
```

creates two separate `vacation` lifetimes.

## Historical Interpretation

The state of a budget at a particular date is determined from all applicable records dated on or before that date.

For an entity, the effective definition at a given date is the latest applicable definition on or before that date within its current lifetime.

State-changing events contribute according to their dates.

Assertions observe state at the end of their specified date.

Metadata values from `meta` records are resolved historically. The effective value of a given key at a date is the latest `meta` record with that key on or before that date.

An envelope that has been closed remains part of historical interpretation. A historical report may therefore show a closed lifetime for dates when it was active.

The inclusive date boundaries described under [`close`](#close) apply here: an envelope is active from the start of its definition date through the whole of its closing date.

A later envelope with the same name after a close begins a new lifetime. Records belonging to the earlier lifetime do not become records of the new lifetime.

Reports describing current active envelopes should omit closed lifetimes unless they are explicitly requested.

Physical file position does not change historical interpretation.

## The Unallocated Pool

A budget holds two kinds of balance:

- the **unallocated pool** — money brought into the budget and not yet given a purpose;
- **envelope balances** — money assigned to a purpose.

Money enters the budget through `allocate` and leaves it through `deallocate`. In between, it is either in the pool or in an envelope, and `assign` and `unassign` move it between the two.

The pool is not a financial account and not an envelope. It is a budget-level balance recording how much money the user has deliberately brought within the budget's scope and has not assigned. The program cannot verify that the money exists outside the budget; the user decides what to include.

Rules:

- **The pool must not become negative.** `assign` and `deallocate` are rejected when the pool does not hold the amount. A tool must not accept the record, warn past it, or let it depend on money allocated later in the file.
- **The pool is not required to be zero.** Leaving money unassigned is valid and expected. The format does not require zero-based budgeting, and tools must not force, sweep, or pressure the pool to zero.
- **The pool has no budget and no lifetime.** It cannot be assigned to, closed, or renamed, and `move` never involves it.
- **The pool is addressable in assertions** as `unassigned`, a reserved word that is never an envelope name.

Like every other balance, the pool is derived from the dated record stream: `allocate` and `unassign` add to it; `assign` and `deallocate` subtract from it.

### The budget identity

Because money is conserved within the budget, every file satisfies:

```text
pool + sum of envelope balances = sum of allocate amounts
                                 - sum of deallocate amounts
                                 - sum of spend amounts
```

for any date, and for the file as a whole. Spending consumes budgeted money; assigning, unassigning, and moving only relocate it. This identity is the arithmetic check for a file and for an implementation of the format: if it fails, some event was evaluated wrongly.

## Envelope Model

An envelope represents money assigned to a particular purpose.

An envelope's budget and available balance are separate concepts. A budget is a plan for spending or for building a fund; the available balance is money that has actually been assigned.

For example:

```text
2026-09-01 envelope groceries budget=500
2026-09-01 allocate 2500.00
2026-09-01 assign groceries 400
2026-09-03 spend groceries 250 account=mastercard
```

can result in:

```text
Unallocated pool: $2100
Budget:           $500
Available:        $150
```

The budget does not itself add money to the envelope, and neither does defining the envelope.

Likewise, an `assign` event moves money from the pool to the envelope but does not change the budget.

Money remains available in an envelope across months until an explicit event changes it. The core format does not require rollover or monthly reset semantics.

## Negative Envelope Balances

Envelope balances may become negative.

A negative balance is a valid state rather than a parsing or semantic error.

For example:

```text
2026-09-08 spend groceries 200 account=mastercard
```

may result in:

```text
Available: -$150
```

if the envelope previously had $50 available.

Programs or user interfaces may flag negative balances as overspending, but the underlying event remains valid.

This allows the file to accurately represent what happened rather than preventing or hiding overspending. It applies to spending only: the unallocated pool cannot go negative, and moves and unassignments are not allowed to create or deepen an envelope's deficit.

## Moving Money

## Moving Money

Moving money between envelopes changes their available balances but does not change their budgets.

For example:

```text
2026-09-08 move groceries dining 50
```

means:

```text
groceries: -50 available
dining:    +50 available
```

The source must hold the amount; a move never overdraws it, and it cannot be used to carry a deficit to another envelope. The destination receives the same amount that is removed from the source.

Money moves between envelopes with `move`. Money moves between the pool and an envelope with `assign` and `unassign`. Money enters or leaves the budget with `allocate` and `deallocate`.

## Funding and Settlement

The core model represents money brought within the budget's scope and then assigned to specific purposes. It does not require events representing every physical transfer of money between real-world accounts.

Funding is `allocate` followed by `assign`: the first says how much money the user is bringing into the budget, the second says what it is for. Real-world movements between bank accounts, credit-card payments, and other external financial operations exist outside the budget's boundary.

Reports may derive funding requirements from:

- what a period's plans imply against current envelope balances; and
- payment account references recorded on spend events, which are free-form tags rather than modelled accounts.

Explicit `fund` or `pay` events are therefore not required by the core format.

The core model does not track physical bank or credit-card balances or require reconciliation. Such features may be added by higher-level tools or future extensions.

## Refunds

A dedicated `refund` event is not part of the core verb set, and a refund is never a negative `spend`. Negative amounts are invalid on money verbs, and a reversal must not be inferred from the sign of an amount.

A refund is money re-entering the budget, so it is recorded as such: `allocate` brings it into the pool, and `assign` gives it back to the envelope.

```text
2026-09-08 allocate 25.00 note="Partial refund from Target"
2026-09-08 assign groceries 25.00
```

The two records mean that $25 entered the budget and was assigned to groceries. The note describes why but does not alter the semantics. Recording it this way keeps `spend` meaning exactly one thing, so a period's spending total remains a clean sum.

A future version or extension may provide richer refund semantics, including an explicit relationship to the original purchase.

## Splitting Purchases

A single real-world purchase may be represented by multiple `spend` events when different portions belong to different envelopes.

For example:

```text
2026-09-14 spend household 32.25 account=visa merchant="Amazon"
2026-09-14 spend hobby 13.50 account=visa merchant="Amazon"
```

The sum of the individual events represents the total purchase amount.

The core format does not currently require a transaction identifier or other structured association between split lines.

A tool may infer that records with the same date, account, and merchant are related, but such inference is not part of the core format and must not be required for correct interpretation.

A future extension may provide explicit transaction association if experience shows that it is necessary for reconciliation or reporting.

## Income and Money Sources

The core model does not require tracking where money brought into the budget originated, and `allocate` is deliberately not an income record.

For example:

```text
2026-09-01 allocate 2500.00
2026-09-01 assign groceries 500.00
```

means that $2500 was brought into the budget and $500 of it was given to the groceries envelope. The file does not need to know whether the money came from a paycheck, existing savings, a transfer, a gift, or another source.

The core model therefore does not require an income or money-source verb, and it does not model expected or future income: money must be allocated before it can be assigned.

A future extension may add explicit source tracking if it becomes useful.

## Validation

Validation determines whether a file conforms to the syntax and semantic rules of the applicable format version.

Validation is distinct from assertion checking. A file may be valid even when a `balance` assertion fails.

### Invalid and Unsupported Records

The format distinguishes three classes of records:

- **Valid:** the record is understood and can be evaluated correctly.
- **Unsupported:** the record may be valid under this format or a newer version, but this implementation does not understand it.
- **Invalid:** the record violates the syntax or semantic rules.

Unknown verbs are unsupported, never malformed. An implementation reports the unsupported verb and its line or date, keeps the line byte-for-byte, never evaluates it, and keeps working on the rest of the file. A line that looks like a dated record but cannot be parsed — for example because it carries an invalid date — is reported as invalid for that line (see [Syntax Errors](#syntax-errors)), but it does not invalidate the file: the line is preserved, never evaluated, and its effect on derived figures is treated conservatively (see [Conservative Evaluation](#conservative-evaluation)). An unsupported record that mentions an envelope name may be pointed at as possibly affected, but that is a hint, never a claim.

This distinction matters because silently skipping an unknown state-changing verb and presenting the resulting balances as authoritative would be misleading. Tools must preserve unsupported content verbatim and must not re-emit or reformat records they did not edit.

### Syntax Errors

Syntax errors prevent a record from being parsed according to the format.

Examples include:

- a missing required argument;
- an invalid date;
- an invalid monetary amount;
- malformed keyword syntax;
- malformed quoting; or
- an invalid name.

Unknown keyword arguments are not syntax errors in permissive mode. They become validation errors when `strict-keys=true` and the keyword is neither defined by the core format nor declared by an applicable extension.

### Semantic/Schema Errors

Semantic or schema errors occur when a syntactically valid record violates the rules of the format.

Examples include:

- referencing an envelope that does not exist;
- referencing a closed envelope for a later state-changing event;
- providing conflicting definitions for the same property on the same date;
- closing an envelope whose available balance is not zero;
- assigning or deallocating more than the unallocated pool holds on that date;
- moving or unassigning more than the source envelope holds on that date;
- specifying a negative amount where the applicable verb prohibits it;
- using an invalid currency or precision; or
- using an undeclared additional keyword while `strict-keys=true`.

An extension keyword that is accepted but not understood by a tool is not itself a semantic error in permissive mode.

A tool that does not implement an extension may report that the extension is unsupported while still preserving the record.

### Conservative Evaluation

Envelope balances are cumulative, so an unsupported record can affect later state. Every derived figure observed on or after the earliest unsupported record's date is **incomplete**; figures strictly before that date are unaffected.

If the file's version is unsupported, if its currency cannot be resolved, or if an unsupported record has no usable date, then the whole file's figures are incomplete.

A tool must not present an incomplete evaluation as authoritative. It may still show the incomplete figures, provided it labels them as such.

### Valid but Noteworthy States

Some states are valid even though a tool may wish to report or highlight them.

Examples include:

- a negative envelope balance;
- an overspent envelope;
- a non-zero unallocated pool, which is expected rather than a problem;
- an unused budget;
- a failed `balance` assertion; or
- an extension keyword whose semantics are not understood by the current tool.

These conditions do not necessarily make the file invalid.

Assertion failures are reported separately from validation errors.

## Program Architecture

An implementation can conceptually separate the system into three layers.

### Parser

Reads text and produces structured records.

The parser is responsible for:

- tokenization;
- quoting;
- dates;
- verbs;
- positional arguments;
- keyword arguments; and
- basic lexical validation.

In permissive mode, the parser should retain unknown keyword arguments rather than discard them. It must also retain unsupported records — unknown verbs and records that look dated but cannot be parsed — byte-for-byte, and mark them as unsupported rather than invalid.

### Model / Evaluator

Interprets parsed records according to the definitions and verb semantics.

It is responsible for:

- applying state-changing events;
- resolving historical definitions;
- calculating the unallocated pool and envelope balances;
- enforcing the sufficiency rules for assignment, deallocation, moving and unassigning;
- handling envelope lifetimes;
- determining applicable currency and precision;
- evaluating assertions;
- resolving metadata values over time; and
- marking derived figures as incomplete on or after the earliest unsupported record's date.

### Reports / UI

Presents derived information to the user.

It may provide:

- the unallocated pool and current envelope balances together;
- historical balances;
- budget progress against what is assigned;
- overspending warnings;
- what a period's plans would require in assignments;
- sorting and formatting;
- validation;
- assertion checking; and
- editing interfaces.

The file itself remains the source of truth.

## Implementation Independence

The format is independent of any particular programming language, operating system, application, or user interface.

An implementation may be:

- a command-line program;
- a web application;
- a mobile application;
- a desktop application;
- a script;
- a library; or
- a text-editor integration.

All such implementations should operate on the same underlying `.txt` representation.

The format does not require a database or proprietary storage system.

A particular implementation may support only part of the extension ecosystem, provided that it preserves unsupported information when rewriting files.

## Forward Compatibility

The format separates stable structural syntax from extensible keyword vocabulary.

By default, unknown keyword arguments are accepted as opaque data. A tool that does not understand an additional keyword may preserve it without interpreting it.

Tools that rewrite budget files must preserve unknown keyword arguments unless the user explicitly requests their removal.

A file may enable stricter keyword validation with:

```text
!options strict-keys=true
```

and declare additional vocabulary with:

```text
!options allow=envelope.category
```

In strict mode, a keyword must be part of the core format or explicitly declared through `allow`.

This makes strict mode useful for typo detection, schema checking, or conformance testing without making the default format closed to extensions.

Extensions may add keyword arguments and define their semantics, but they must not redefine the meaning of core verbs, positional arguments, or core keyword arguments.

Unknown verbs are unsupported, not invalid. New verbs therefore require explicit support from the applicable format version or extension before they can be evaluated.

Future versions should favor additive changes that preserve the meaning of existing files.

## Core Design Rules

The following rules summarize the current design.

1. Files are ordinary UTF-8 `.txt` files.
2. There is no required header or special file wrapper.
3. Dated records use `DATE VERB POSITIONAL... KEY=VALUE...`.
4. File-level declarations use the `!` prefix.
5. Money verbs that name an envelope are subject-first: the envelope or envelopes precede the amount. `allocate` and `deallocate` take only an amount, because no envelope is involved.
6. Positional arguments always precede keyword arguments.
7. Each core verb explicitly defines its required and optional arguments.
8. Unknown verbs are unsupported, not invalid; they are reported, preserved verbatim, and never evaluated.
9. Invalid and unsupported records are distinct, and incomplete evaluation must never be presented as authoritative.
10. Because balances are cumulative, every derived figure on or after the earliest unsupported record's date is incomplete.
11. Unknown keywords are accepted and preserved by default.
12. `strict-keys=true` provides opt-in strict keyword validation.
13. Extensions must not redefine core semantics.
14. Names use canonical kebab-case and support Unicode; names are compared as exact code-point sequences with no silent normalization.
15. `unassigned` is a reserved word naming the unallocated pool, and is never an envelope name.
16. Unquoted values are whitespace-delimited; writers quote only when required.
17. Money is represented as exact decimal quantities, never binary floating point.
18. Ordinary amounts use `[0-9]+(\.[0-9]+)?`; `balance` alone accepts a leading `-`.
19. Over-precision is rejected rather than rounded.
20. One currency per file, declared by `!options currency=...`; cross-currency conversion is out of scope.
21. Currency precision is normative, and an unknown currency is unsupported.
22. Ordinary money-changing verbs use non-negative amounts; a reversal is never expressed by the sign of an amount.
23. Zero amounts are valid and have no effect.
24. Blank lines are insignificant.
25. Physical file ordering does not establish chronology.
26. Records on the same date are applied as a set; their line order never changes the result.
27. Within a date, a balance's inflows are applied before that date's outflows are checked.
28. Files are freely editable rather than append-only.
29. Money enters the budget through `allocate`, which increases the unallocated pool, and leaves it through `deallocate`.
30. `assign` moves money from the pool to an envelope; `unassign` moves it back to the pool.
31. The unallocated pool must not become negative; assignment and deallocation are rejected when the pool does not hold the amount.
32. The pool is not required to be zero, and tools must not force, sweep, or pressure it to zero.
33. The pool is a budget-level balance: not a financial account, and not an envelope.
34. `pool + sum of envelope balances = allocate - deallocate - spend` holds for every date and for the file as a whole.
35. Envelope balances may become negative through spending, and that is a valid state.
36. Moving or unassigning more than the source envelope holds is invalid; a deficit is never carried from one envelope to another.
37. `move` transfers assigned money between envelopes and never involves the pool.
38. Definitions are dated and historically applicable.
39. Later definitions inherit unspecified properties within the same lifetime.
40. A budget carries no period; tools name the window they compare against instead of assuming a budget is periodic.
41. `accumulates=true` marks a budget as a fund, compared against the available balance rather than against a window's spending.
42. `period` is reserved for the period extension; tools that do not implement it preserve it, report it as not applied, and let it change no figure.
43. `formerly=NAME` renames an envelope's active lifetime in place: one identity, with the balance, properties and history carried over, and no close required.
44. A name is valid through its rename date and invalid after it; a name that has been used before cannot be reused by a rename.
45. The unquoted sentinel `none` clears a clearable optional property and is not a general null value.
46. Envelope lifecycle boundaries are inclusive dates, and physical line order never determines lifecycle or event ordering.
47. Closing an envelope ends its current lifetime and requires a zero balance; `unassign` is the natural way to empty an envelope first.
48. Reusing a closed envelope name no earlier than the day after the close creates a new lifetime.
49. Budgets and available balances are distinct concepts: a budget is a plan, not money.
50. `spend` removes available money from an envelope as spending.
51. `balance` asserts a derived balance — an envelope's or the pool's — without changing state.
52. `note` records free-form prose without changing state.
53. `meta` stores extension metadata with historical context.
54. `!meta` stores static file-level metadata for extensions.
55. `account=` on a spend is a free-form reporting tag; the core model does not model accounts, card cycles, or settlement.
56. Recurring allocations, rollover, and monthly resets are not core semantics.
57. Derived information should generally be calculated rather than duplicated in the source file.
58. Tools preserve information they do not understand when rewriting files, and do not re-emit records they did not edit.
59. The plain-text file remains useful without specialized software.
60. Higher-level tools may automate workflows by generating ordinary core records.
61. A version token is strictly `MAJOR.MINOR`; an absent version means `0.1`, the current version, and a different well-formed version is unsupported.
62. Conflicting duplicate singleton options or `!meta` keys are invalid; identical duplicates are harmless.

## Not Yet Specified

The following features are deliberately deferred. They must not be added speculatively.

- comment syntax;
- income and money-source tracking (allocation is deliberately source-agnostic);
- assigning against expected or future income;
- a dedicated refund or reimbursement verb, and explicit linkage to the original purchase;
- transaction or record identifiers (`id=`);
- transaction association for splits;
- temporal budget periods (`period=...`), recurring allocations, and rollover;
- modelled accounts, card cycles, statement settlement, and reconciliation;
- locked or closed reporting periods;
- currency conversion;
- the complete lexical grammar for names and unquoted values;
- the complete escape-sequence grammar;
- the formal extension/version mechanism beyond keyword vocabulary;
- report formats and required reports; and
- the exact representation of unsupported extensions in user interfaces.

## Design Goal

The ultimate test of the format is that a person who has never seen the implementing software can still understand the important parts of a budget file.

For example:

```text
!options version=0.1
!options currency=USD
!meta ui.theme="dark"

2026-01-01 envelope groceries budget=500.00
2026-01-01 envelope dining budget=150.00
2026-01-01 envelope vacation budget=200.00
2026-01-01 meta envelopes.groceries.icon "cart"

2026-09-01 allocate 2500.00
2026-09-01 assign groceries 500.00
2026-09-01 assign dining 150.00
2026-09-01 assign vacation 200.00
2026-09-01 note September plan

2026-09-03 spend groceries 63.42 account=mastercard merchant="Whole Foods Market"
2026-09-05 spend dining 27.18 account=mastercard merchant="Restaurant"
2026-09-08 move groceries dining 50.00
2026-09-30 balance dining 172.82
2026-09-30 balance unassigned 1650.00
```

Anyone reading that can see what money was brought into the budget, what each envelope was given, what was spent, and what is still unassigned.

The syntax should remain understandable even if the software used to create and interpret the file no longer exists.

The format prioritizes clarity, editability, predictable parsing, extensibility, and long-term durability over minimizing every possible character or modeling every aspect of personal finance.
