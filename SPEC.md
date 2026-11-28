# Plain Text Budget Format Specification

**Status:** Draft  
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

The format is a budgeting model, not a general-purpose accounting system. In particular, the core model represents money assigned to envelopes rather than physical bank or credit-account balances.

This specification defines both the common language and the core verb semantics. Implementations may provide additional user interfaces, reports, and extensions without changing the meaning of the core format.

## File Format

A budget file is an ordinary UTF-8 text file, conventionally using the `.txt` extension.

There is no required header, metadata section, YAML frontmatter, or wrapper syntax.

A file may contain dated records and file-level declarations.

For example:

```text
!options version=1.0
!options currency=USD
!meta accounts.mastercard.icon="credit-card"

2026-01-01 envelope groceries budget=500
2026-01-01 meta accounts.mastercard.cycle "19..20"
2026-01-01 meta accounts.mastercard.due 28

2026-09-01 allocate groceries 500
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
2026-09-01 allocate groceries 500
2026-09-03 spend groceries 20 account=visa
```

Programs must not assume that physical file order represents chronology.

A program may provide a sorting operation that rearranges dated records according to their dates. Sorting must not otherwise change their meaning.

## Verbs

The second token on a dated record is a verb.

The core format defines:

- `allocate` — add money to an envelope from outside the budgeting model.
- `spend` — remove money from an envelope as spending.
- `move` — transfer available money between envelopes.
- `deallocate` — remove money from an envelope and return it outside the budgeting model. It is the mirror of `allocate`: it decreases an envelope's allocation and removes that money from the budgeting model.
- `envelope` — define an envelope and its properties.
- `close` — end the current lifetime of an envelope.
- `balance` — assert an envelope's available balance.
- `note` — record human-readable information.
- `meta` — store extension metadata with historical context.

The core format also defines the file-level `!options` and `!meta` declarations.

Each verb explicitly defines its required and optional arguments and semantic behavior. Unknown verbs are unsupported, not invalid: a reader must preserve them and must not assume they are malformed.

Money verbs are subject-first. The envelope or envelopes being acted upon precede the amount: `allocate ENVELOPE AMOUNT`, `spend ENVELOPE AMOUNT`, `deallocate ENVELOPE AMOUNT`, `move FROM_ENVELOPE TO_ENVELOPE AMOUNT`, and `balance ENVELOPE AMOUNT`.

Entity references must resolve to an applicable definition. Events never implicitly create entities.

### `allocate`

Adds money to an envelope's available balance.

Syntax:

```text
DATE allocate ENVELOPE AMOUNT [KEYWORD_ARGUMENT...]
```

Required positional arguments:

1. `ENVELOPE` — the name of an existing envelope.
2. `AMOUNT` — a non-negative monetary amount.

Optional keyword arguments:

- `note=TEXT` — a human-readable annotation.

Example:

```text
2026-09-01 allocate groceries 500 note="September allocation"
```

`allocate` is additive. It increases the envelope's available balance by `AMOUNT`; it does not set, replace, or otherwise modify the envelope's budget target.

An `allocate` event may be used when money enters the budgeting model from outside the model, including money being added back after a refund.

An envelope must already be defined and active when referenced. An `allocate` event never creates an envelope.

An amount of zero is valid and has no effect.

Negative amounts are invalid; `allocate` is never used to remove money from an envelope.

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

`spend` decreases the envelope's available balance by the specified amount. It does not change the envelope's budget target.

A spend may result in a negative envelope balance. This is a valid state and is not a validation error.

A spend event does not directly modify an account balance or record payment of a credit-card statement. Reports may use the account reference to analyze spending patterns and funding requirements.

An envelope must already be defined and active when referenced. A `spend` event never creates an envelope.

An amount of zero is valid and has no effect.

Negative amounts are invalid; `spend` is never used to add money to an envelope.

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

A `move` does not change either envelope's budget target.

The source envelope does not need to have sufficient available money. A move may therefore result in a negative source balance.

Both envelopes must already be defined and active when referenced. A `move` event never creates an envelope.

The source and destination envelopes must be distinct.

An amount of zero is valid and has no effect.

Negative amounts are invalid; `move` is never used to reverse the direction of a transfer.

### `deallocate`

Removes money from an envelope and returns it outside the budgeting model.

Syntax:

```text
DATE deallocate ENVELOPE AMOUNT [KEYWORD_ARGUMENT...]
```

Required positional arguments:

1. `ENVELOPE` — the name of an existing envelope.
2. `AMOUNT` — a non-negative monetary amount.

Optional keyword arguments:

- `note=TEXT` — a human-readable annotation.

Example:

```text
2026-09-30 deallocate vacation 250 note="Moved leftover to external savings"
```

`deallocate` decreases the envelope's available balance by the specified amount. It does not change the envelope's budget target.

A `deallocate` event represents money leaving the budgeting model without being recorded as spending. For example, unused money may be transferred to external savings that are not represented by an envelope.

The source envelope does not need to have sufficient available money. A `deallocate` event may therefore result in a negative envelope balance.

An envelope must already be defined and active when referenced. A `deallocate` event never creates an envelope.

An amount of zero is valid and has no effect.

Negative amounts are invalid; `deallocate` is never used to add money to an envelope.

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

An envelope definition establishes that the named envelope exists and describes its properties. It does not allocate money to the envelope or otherwise change its available balance.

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

A `close` dated `D` is effective at the end of day `D`. An envelope is active from the start of its definition date through the whole of its closing date, so every record dated `D` still applies to the existing lifetime, including the close itself. The envelope's available balance must be zero at the end of `D`.

A new lifetime with the same name may begin no earlier than `D+1`. A close and a redefinition of the same envelope on the same date are invalid. This is date granularity, not timestamps: physical line order never determines lifecycle or event ordering.

Closing an envelope does not delete the envelope or its history. The closed lifetime remains available for historical interpretation and reporting, but it is no longer active.

A closed envelope cannot be referenced by `allocate`, `spend`, `move`, or `deallocate` after its closing date.

A later `envelope` definition using the same name begins a new lifetime rather than reopening the previous one.

Properties do not inherit across a close boundary.

For example:

```text
2026-01-01 envelope vacation budget=1000
2026-09-30 deallocate vacation 250
2026-09-30 close envelope vacation
2027-01-01 envelope vacation budget=1500
```

The first `vacation` lifetime and the second `vacation` lifetime are separate. Closing itself does not change the available balance.

### `balance`

Asserts the available balance of an envelope at the end of a date.

Syntax:

```text
DATE balance ENVELOPE AMOUNT [KEYWORD_ARGUMENT...]
```

Required positional arguments:

1. `ENVELOPE` — the name of an envelope.
2. `AMOUNT` — the expected available balance.

Optional keyword arguments:

- `note=TEXT` — a human-readable annotation.

Example:

```text
2026-09-30 balance entertainment -50.00
```

The assertion succeeds when the envelope's derived available balance at the end of `DATE` equals `AMOUNT`.

A `balance` assertion does not change the envelope's available balance.

The envelope must exist by the date being asserted. A balance assertion never creates an envelope.

The asserted amount may be negative because envelope balances may be negative.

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
2026-01-01 meta accounts.mastercard.cycle "19..20"
2026-01-01 meta accounts.mastercard.due 28
2026-06-01 meta accounts.mastercard.due 25
2026-01-01 meta ui.rule "a=b"
```

An unquoted value that the tokenizer would interpret as a keyword argument, such as `a=b`, is a missing-value error. Such a record is reported as missing its required value, with a diagnostic explaining that the value must be quoted.

`meta` stores opaque key-value data intended for use by extensions. The core format does not interpret the meaning of specific keys or values.

Keys support hierarchical namespacing using periods. For example:

- `accounts.mastercard.cycle` — properties scoped to a specific account
- `envelopes.groceries.category` — properties scoped to a specific envelope
- `ui.theme` — global configuration

The exact semantics of any particular key or namespace are defined by the applicable extension. An implementation may understand the extension, preserve it without interpreting it, or report that the extension is unsupported.

`meta` is a dated record and participates in historical interpretation. A later `meta` record with the same key overrides the previous value for dates on or after the later record's date.

For example:

```text
2026-01-01 meta accounts.mastercard.due 28
2026-06-01 meta accounts.mastercard.due 25
```

means the due date is 28 before June 1 and 25 beginning June 1.

A `meta` record has no effect on financial state, envelope balances, or core definitions.

### `options`

`options` is a file-level declaration rather than a dated verb.

Syntax:

```text
!options [KEYWORD_ARGUMENT...]
```

Examples:

```text
!options version=1.0
!options currency=USD
!options strict-keys=true
```

Options configure how the file is interpreted. They do not record financial events, define entities, or change envelope balances.

Options apply to the entire file regardless of their physical position.

The `version` option identifies the version of the file format used by the file. A version token is strictly `MAJOR.MINOR`, for example `1.0`. Tokens such as `1`, `1.00`, and `v1.0` are invalid. An absent version means version `1.0`. Newly generated files should declare the version explicitly.

A well-formed but different version, such as `1.1` or `2.0`, is unsupported rather than invalid. An implementation that does not support the declared version must report it and treat derived figures as incomplete; it must not present them as authoritative. See [Invalid and Unsupported Records](#invalid-and-unsupported-records).

The `currency` option declares the file's single currency. Every monetary amount in the file — budget targets, all money verbs, and balance assertions — is expressed in that currency. Cross-currency conversion is out of scope. An unknown or missing currency is unsupported: an implementation must never guess a precision such as two decimal places.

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
!meta accounts.mastercard.icon="credit-card"
!meta accounts.mastercard.color="#ff0000"
!meta ui.theme="dark"
```

File-level `!meta` stores static metadata intended for use by extensions. Unlike the dated `meta` verb, file-level `!meta` does not participate in historical interpretation and cannot be redefined over time.

File-level `!meta` is appropriate for metadata that applies globally to the file or to an entity regardless of date, such as UI preferences, display colors, or other static configuration.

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
- cannot be a date or a plain number; and
- cannot be the sentinel `none`.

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

The file has one currency, declared by `!options currency=...`. That single currency covers budget targets, all money verbs, and balance assertions. Cross-currency conversion is out of scope.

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
2026-09-08 allocate groceries 100
```

is valid.

This is invalid:

```text
2026-09-08 allocate groceries -100
```

A negative value must not be interpreted as reversing the meaning of the verb.

Likewise:

```text
2026-09-08 spend groceries -100
```

is invalid rather than meaning "add $100 to groceries."

A zero amount is valid and has no effect. A writer may omit zero-value records it generates, but must preserve existing zero records during an ordinary save.

If a future operation needs to represent a reversal, correction, withdrawal, or other opposite-direction operation, it should have an explicit semantic representation rather than relying on negative amounts.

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
2026-09-01 allocate groceries 500
2026-09-01 allocate dining 150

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
2026-09-30 allocate entertainment 100
```

has the same resulting balance as:

```text
2026-09-30 allocate entertainment 100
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
- Events: `allocate`, `spend`, `move`, `deallocate`, `close`.
- Assertions: `balance`.
- Prose: `note`.
- Configuration: `!options`, `!meta`.

### Events

Events describe something that happened and may change budgeting state.

Examples include:

```text
2026-09-01 allocate groceries 500
2026-09-03 spend groceries 42.18 account=mastercard
2026-09-08 move groceries dining 50
2026-09-30 deallocate groceries 25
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

## Envelope Model

An envelope represents money assigned to a particular purpose.

An envelope's budget target and available balance are separate concepts.

For example:

```text
2026-09-01 envelope groceries budget=500
2026-09-01 allocate groceries 400
2026-09-03 spend groceries 250 account=mastercard
```

can result in:

```text
Budget target: $500
Available:     $150
```

The budget target does not itself add money to the envelope.

Likewise, an `allocate` event adds money but does not change the budget target.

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

This allows the file to accurately represent what happened rather than preventing or hiding overspending.

## Moving Money

Moving money between envelopes changes their available balances but does not change their budget targets.

For example:

```text
2026-09-08 move groceries dining 50
```

means:

```text
groceries: -50 available
dining:    +50 available
```

A move may result in a negative source balance.

The destination receives the same amount that is removed from the source.

Money is moved only between envelopes by the core `move` event. Moving money to or from the external world is represented by `allocate` or `deallocate`.

## Funding and Settlement

The core budgeting model represents the assignment of money to specific purposes within the budget.txt boundary. It does not require events representing every physical transfer of money between real-world accounts.

The budget.txt format tracks how money is allocated to envelopes and spent from those envelopes. Real-world movements between bank accounts, credit card payments, and other external financial operations exist outside the budget.txt boundary.

Reports may derive funding requirements from:

- envelope spending; and
- payment account references recorded on spend events.

Explicit `fund` or `pay` events are therefore not required by the core format.

The core model does not track physical bank or credit-card balances or require reconciliation. Such features may be added by higher-level tools or future extensions.

## Refunds

A dedicated `refund` event is not part of the core verb set.

A refund that adds money back to an envelope may be represented using `allocate`, because the budgeting effect is that money becomes available again.

For example:

```text
2026-09-08 allocate groceries 25.00 note="Partial refund from Target"
```

The allocation means only that $25 was added to the envelope. The note describes why but does not alter the semantics.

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

The core model does not require tracking where allocated money originated.

For example:

```text
2026-09-01 allocate groceries 500
```

means that $500 became available to the groceries envelope.

It does not require the file to know whether the money came from a paycheck, existing savings, a transfer, a gift, or another source.

The core model therefore does not require an income or money-source verb.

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
- a move that makes the source envelope negative;
- an overspent envelope;
- an unused budget target;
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
- calculating envelope balances;
- handling envelope lifetimes;
- determining applicable currency and precision;
- evaluating assertions;
- resolving metadata values over time; and
- marking derived figures as incomplete on or after the earliest unsupported record's date.

### Reports / UI

Presents derived information to the user.

It may provide:

- current balances;
- historical balances;
- budget progress;
- overspending warnings;
- credit-card statement totals;
- funding requirements;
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
5. Money verbs are subject-first: the envelope or envelopes precede the amount.
6. Positional arguments always precede keyword arguments.
7. Each core verb explicitly defines its required and optional arguments.
8. Unknown verbs are unsupported, not invalid; they are reported, preserved verbatim, and never evaluated.
9. Invalid and unsupported records are distinct, and incomplete evaluation must never be presented as authoritative.
10. Because balances are cumulative, every derived figure on or after the earliest unsupported record's date is incomplete.
11. Unknown keywords are accepted and preserved by default.
12. `strict-keys=true` provides opt-in strict keyword validation.
13. Extensions must not redefine core semantics.
14. Names use canonical kebab-case and support Unicode; names are compared as exact code-point sequences with no silent normalization.
15. Unquoted values are whitespace-delimited; writers quote only when required.
16. Money is represented as exact decimal quantities, never binary floating point.
17. Ordinary amounts use `[0-9]+(\.[0-9]+)?`; `balance` alone accepts a leading `-`.
18. Over-precision is rejected rather than rounded.
19. One currency per file, declared by `!options currency=...`; cross-currency conversion is out of scope.
20. Currency precision is normative, and an unknown currency is unsupported.
21. Ordinary money-changing verbs use non-negative amounts.
22. Zero amounts are valid and have no effect.
23. Negative envelope balances are valid.
24. Insufficient envelope funds do not invalidate spending, moving, or deallocation.
25. Blank lines are insignificant.
26. Physical file ordering does not establish chronology.
27. Same-day record order does not establish an implicit before/after relationship.
28. Files are freely editable rather than append-only.
29. Definitions are dated and historically applicable.
30. Later definitions inherit unspecified properties within the same lifetime.
31. A version token is strictly `MAJOR.MINOR`; an absent version means `1.0`, and a different well-formed version is unsupported.
32. Conflicting duplicate singleton options or `!meta` keys are invalid; identical duplicates are harmless.
33. The unquoted sentinel `none` clears a clearable optional property and is not a general null value.
34. Envelope lifecycle boundaries are inclusive dates, and physical line order never determines lifecycle or event ordering.
35. Closing an envelope ends its current lifetime.
36. Reusing a closed envelope name no earlier than the day after the close creates a new lifetime.
37. Budget targets and available balances are distinct concepts.
38. `allocate` adds available money to an envelope.
39. `spend` removes available money as spending.
40. `move` transfers available money between envelopes.
41. `deallocate` removes available money from the budgeting model and is the mirror of `allocate`.
42. `balance` asserts derived available balance without changing state.
43. `note` records free-form prose without changing state.
44. `meta` stores extension metadata with historical context.
45. `!meta` stores static file-level metadata for extensions.
46. Accounts are optional to the core envelope model.
47. Credit-card funding and settlement are derived/account-aware concerns rather than required core events.
48. Recurring allocations, rollover, and monthly resets are not core semantics.
49. Derived information should generally be calculated rather than duplicated in the source file.
50. Tools preserve information they do not understand when rewriting files, and do not re-emit records they did not edit.
51. The plain-text file remains useful without specialized software.
52. Higher-level tools may automate workflows by generating ordinary core records.
53. A budget carries no period; tools name the window they compare against instead of assuming a budget is periodic.
54. `accumulates=true` marks a budget as a fund, compared against the available balance rather than against a window's spending.
55. `period` is reserved for the period extension; tools that do not implement it preserve it, report it as not applied, and let it change no figure.
56. `formerly=NAME` renames an envelope's active lifetime in place: one identity, with the balance, properties and history carried over, and no close required.
57. A name is valid through its rename date and invalid after it; a name that has been used before cannot be reused by a rename.

## Not Yet Specified

The following features are deliberately deferred. They must not be added speculatively.

- comment syntax;
- income/money-source tracking and "ready to assign";
- transaction or record identifiers (`id=`);
- transaction association for splits;
- envelope renaming;
- budget periods, recurring allocations, and rollover;
- account definitions;
- reconciliation and locked periods;
- refund semantics;
- currency conversion;
- the complete lexical grammar for names and unquoted values;
- the supported currency identifier set and exact precision/rounding rules;
- the complete escape-sequence grammar;
- the formal extension/version mechanism beyond keyword vocabulary;
- report formats and required reports; and
- the exact representation of unsupported extensions in user interfaces.

## Design Goal

The ultimate test of the format is that a person who has never seen the implementing software can still understand the important parts of a budget file.

For example:

```text
!options version=1.0
!options currency=USD
!meta accounts.mastercard.icon="credit-card"

2026-01-01 envelope groceries budget=500.00
2026-01-01 envelope dining budget=150.00
2026-01-01 envelope vacation budget=200.00
2026-01-01 meta accounts.mastercard.cycle "19..20"
2026-01-01 meta accounts.mastercard.due 28

2026-09-01 allocate groceries 500.00
2026-09-01 allocate dining 150.00
2026-09-01 allocate vacation 200.00
2026-09-01 note September plan

2026-09-03 spend groceries 63.42 account=mastercard merchant="Whole Foods Market"
2026-09-05 spend dining 27.18 account=mastercard merchant="Restaurant"
2026-09-08 move groceries dining 50.00
2026-09-30 balance dining 172.82
```

The syntax should remain understandable even if the software used to create and interpret the file no longer exists.

The format prioritizes clarity, editability, predictable parsing, extensibility, and long-term durability over minimizing every possible character or modeling every aspect of personal finance.

