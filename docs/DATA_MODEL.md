# Data model

This document is part of the specification of fundus (see the
[README](../README.md)). It describes what the graph holds, how it changes and
how it grows. Where it describes something that is not built yet, a marker
names the issue that builds it. Nothing is built yet.

## Layers

The graph has four layers. Each layer points to the one above it.

```text
topic          a coarse frame, such as the heating or the narrow-gauge railway
  matter       one subject over time, mostly with the same people
    entry      one mail, message, letter, event, pull request, photo …
      entities people, organizations, documents, appointments …
```

- An **entry** is anything that happens or arises at one point in time. Its
  source is a property, not its kind: a mail, a message and a scanned letter
  are all entries.
- A **matter** gathers entries from any source into one history, such as the
  gas connection of the combined heat and power unit. An entry can belong to
  more than one matter.
- A **topic** is the coarse frame. What belongs to a topic only loosely hangs on
  the topic, not on a matter.

Matters and topics are not built yet
([#20](https://github.com/Nebensound/fundus/issues/20),
[#23](https://github.com/Nebensound/fundus/issues/23)).

## Nodes

The schema starts small and grows from the data (see
[schema versions](#schema-versions)). Schema version 1 holds:

| Node           | Holds                                                                                                                                                                                                      |
| -------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `entry`        | Source, source id, point in time, short summary, embedding, schema version, and a sub-record with the fields only its source has (for mail: account, folder, subject). Never the full text of a reference. |
| `identifier`   | A mail address, phone number, messenger id or GitHub handle. It belongs to a person; it is not the person.                                                                                                 |
| `person`       | A name and the reference to the contact in macOS Contacts, where there is one.                                                                                                                             |
| `organization` | A company, an authority, an association.                                                                                                                                                                   |
| `document`     | An invoice, offer, contract, notice or data sheet, with its number and where it lives.                                                                                                                     |
| `appointment`  | A date, a place and the people involved.                                                                                                                                                                   |

Later schema versions add `matter` and `topic`
([#20](https://github.com/Nebensound/fundus/issues/20),
[#23](https://github.com/Nebensound/fundus/issues/23)) and `suggestion`
([#14](https://github.com/Nebensound/fundus/issues/14)). Candidates beyond those
are devices ([#37](https://github.com/Nebensound/fundus/issues/37)), places,
orders and payments.

An entry is identified by its source and its source id. Writing the same entry
twice leaves one entry, so that every connector may deliver an entry again
without harm. Not built yet: [#4](https://github.com/Nebensound/fundus/issues/4).

Two decisions keep every later source possible and must not be undone:

1. The base node is `entry`, not `mail`. What only mail has stays in the
   sub-record of its source.
2. A person never hangs on an address. Addresses and numbers are identifiers
   that belong to a person.

## Edges

| Edge         | From → to                                           |
| ------------ | --------------------------------------------------- |
| `has`        | `person` → `identifier`                             |
| `sends`      | `identifier` → `entry`                              |
| `to`         | `entry` → `identifier`                              |
| `mentions`   | `entry` → `organization`, `document`, `appointment` |
| `answers`    | `entry` → `entry`                                   |
| `belongs_to` | `entry` → `matter`                                  |
| `part_of`    | `matter` → `topic`, `entry` → `topic`               |

Not built yet: [#4](https://github.com/Nebensound/fundus/issues/4); `answers`
with [#9](https://github.com/Nebensound/fundus/issues/9), `belongs_to` and
`part_of` with [#20](https://github.com/Nebensound/fundus/issues/20) and
[#23](https://github.com/Nebensound/fundus/issues/23).

## Provenance

Every edge carries where it came from:

- `origin`: `rule`, `model` or `confirmed`.
- `confidence`: a number from 0 to 1 for an edge a model made.
- `model` and `schema_version`: which model, against which schema.
- `event`: the event that made it.

## Event log

Every change to the graph is an event in an append-only log beside the graph:
an entry written, an edge made, a suggestion raised, answered or corrected. An
event names who or what made the change, and for a model the model and the
schema version. An event is never changed or removed; a change is reversed by a
new event.

The graph can be dropped at any time and rebuilt from the sources and the
event log (`fundus rebuild`). It is a derived index, so losing it loses time,
not data.

Not built yet: [#5](https://github.com/Nebensound/fundus/issues/5).

## Schema versions

Each entry and each edge names the schema version it was made with.

The extraction returns, beside the types of the schema, a free field `other`.
What keeps appearing there becomes the next type. A new schema version does not
send every entry through the model again: full text and embeddings select the
entries that can contain the new type, and only those are extracted again,
through the backlog, so that new entries still come first. Not built yet:
[#10](https://github.com/Nebensound/fundus/issues/10),
[#26](https://github.com/Nebensound/fundus/issues/26).

## Matters

### Assignment

A new entry is assigned in three steps, so that its cost does not depend on how
old or large a matter is:

1. Without a model: the vector index and the people involved give the few
   matters that come into question.
2. The model chooses among those candidates, or none.
3. The model writes the matter's summary forward from the previous summary and
   the new entry alone, never from the whole history.

An unsure choice becomes a [suggestion](#suggestions). Not built yet:
[#20](https://github.com/Nebensound/fundus/issues/20),
[#21](https://github.com/Nebensound/fundus/issues/21).

### Summary

A matter carries its state: what has happened, what is open, who is waiting for
whom. Each summary names the entries it covers; earlier summaries stay in the
event log.

### Lifecycle

- A single entry opens no matter. It stays loose until a second entry belongs
  with it.
- A matter without new entries goes dormant. It is not closed and wakes on the
  next entry.
- When a matter goes dormant, and whether a matter is ever closed, is open:
  [#25](https://github.com/Nebensound/fundus/issues/25).

Not built yet: [#22](https://github.com/Nebensound/fundus/issues/22).

### Boundaries

A matter has a clear subject and mostly the same people; what fits only loosely
hangs on the topic. A weekly pass over the matters that changed suggests merges
and splits. Boundaries are expected to feel off at first and to settle with
corrections. Not built yet:
[#24](https://github.com/Nebensound/fundus/issues/24).

## Suggestions

Whatever the tool is unsure about becomes a suggestion: an identifier that
probably belongs to a person, a new contact from a signature, an entry that
probably belongs to a matter, two matters to merge.

| Answer  | Effect                                                                                         |
| ------- | ---------------------------------------------------------------------------------------------- |
| yes     | Applied to the graph and, where it concerns a person, to macOS Contacts.                       |
| correct | The suggestion is changed first, then applied as changed.                                      |
| no      | Rejected and remembered for its evidence. The same suggestion comes back only on new evidence. |
| later   | Stays open.                                                                                    |

Every answer is an event and is what later assignments learn from. Not built
yet: [#14](https://github.com/Nebensound/fundus/issues/14). Where suggestions
are answered day to day is open
([#15](https://github.com/Nebensound/fundus/issues/15)); the command line comes
first ([#16](https://github.com/Nebensound/fundus/issues/16)).

## People and Contacts

macOS Contacts is the source of people. Every contact is a person, and its mail
addresses and phone numbers are its identifiers, so most senders are known
before a model runs. Not built yet:
[#12](https://github.com/Nebensound/fundus/issues/12).

An identifier that no contact holds is resolved by rule where the rule is sure
(a reply chain with a known person) and otherwise through a suggestion. Nothing
unsure is linked without a confirmation. Not built yet:
[#13](https://github.com/Nebensound/fundus/issues/13).

A confirmed suggestion that concerns a person is written back to macOS Contacts.
The model never writes to Contacts; a contact changed in the meantime is not
overwritten. Not built yet:
[#17](https://github.com/Nebensound/fundus/issues/17).
