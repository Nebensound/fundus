# Data model

This document is part of the specification of fundus (see the
[README](../README.md)). It describes what the graph holds, how it changes and
how it grows: what fundus derives, with where it came from and what held
before. Where it describes something that is not built yet, a marker
names the issue that builds it. Nothing is built yet.

## Layers

The graph has four layers. Each layer points to the one above it.

```text
topic          a frame, such as a house; topics can hold topics, such as its heating
  matter       one subject over time, mostly with the same people
    entry      one mail, message, letter, event, pull request, photo …
      entities people, organizations, documents, appointments …
```

- An **entry** is anything that happens or arises at one point in time. Its
  source is a property, not its kind: a mail, a message and a scanned letter
  are all entries.
- A **matter** gathers entries from any source into one history, such as a new
  gas connection. An entry can belong to
  more than one matter.
- A **topic** is the frame around matters. What belongs to a topic only loosely
  hangs on the topic, not on a matter. Topics form a tree (see
  [topics](#topics)).

Matters and topics are not built yet
([#20](https://github.com/Nebensound/fundus/issues/20),
[#23](https://github.com/Nebensound/fundus/issues/23)).

## Nodes

The schema starts small and grows from the data (see
[schema versions](#schema-versions)). Schema version 1 holds:

| Node           | Holds                                                                                                                                                                                                                                                                                                                                                                                                  |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `entry`        | Source, source id, point in time, state (fetched, filtered, extracted, failed), since when its source is gone, the rule that filtered it, the language of the original, short summary, schema version, visibility, the list `other` from the extraction, and a sub-record with the fields only its source has (for mail: subject, content hash and its locations). Never the full text of a reference. |
| `identifier`   | A mail address, phone number, messenger id, GitHub handle, domain, VAT id or register number. It belongs to a person or an organization; it is not the person or the organization.                                                                                                                                                                                                                     |
| `person`       | A name and the reference to its contact in macOS Contacts.                                                                                                                                                                                                                                                                                                                                             |
| `organization` | A company, an authority, an association, with a stable id of its own and a name.                                                                                                                                                                                                                                                                                                                       |
| `document`     | An invoice, offer, contract, notice or data sheet, with its issuer, number, date and where it lives; for invoices, offers and notices amount, currency, net, gross or unclear, and due date.                                                                                                                                                                                                           |
| `appointment`  | A date, a place and the people involved, as an entry mentions it.                                                                                                                                                                                                                                                                                                                                      |
| `embedding`    | The vector of an entry for one embedding model, with the model and its dimension.                                                                                                                                                                                                                                                                                                                      |

Later schema versions add `matter`, `open_point` and `topic`
([#20](https://github.com/Nebensound/fundus/issues/20), [#48](https://github.com/Nebensound/fundus/issues/48),
[#23](https://github.com/Nebensound/fundus/issues/23)) and `suggestion`
([#14](https://github.com/Nebensound/fundus/issues/14)). Candidates beyond those
are devices ([#37](https://github.com/Nebensound/fundus/issues/37)), places,
orders and payments.

Two decisions keep every later source possible and must not be undone:

1. The base node is `entry`, not `mail`. What only mail has stays in the
   sub-record of its source.
2. A person never hangs on an address. Addresses and numbers are identifiers
   that belong to a person.

## Identity

Every node's record id follows from its content, so that writing it again is an
upsert and every connector may deliver an entry again without harm:

```text
entry:['mail', '<message-id@example.com>']
identifier:['email', 'name@example.com']
identifier:['phone', '+4930123456']
```

- Identifiers are normalized first: mail addresses in lower case, phone numbers
  in E.164 with a configured default region.
- One mail in several accounts or folders is one entry. Its sub-record lists
  every location (account, folder, UID); when a location disappears, only that
  location goes. The same Message-ID with a different content hash (sender,
  date, text) is a second entry, and fundus warns about it, because some
  programs give out one Message-ID twice.
- A document is identified by its issuer and its number, so the invoice in a
  mail and the reminder in a scanned letter are one document.
- An organization has a stable id of its own, not derived from a name or a
  domain. It is recognised by its identifiers: domains (a subdomain such as
  `mail.` or `news.` maps to its main domain by rule; a webmail domain never
  belongs to an organization), VAT id and register number. A name is only a
  hint: a new name like a known organization becomes the suggestion "is this
  X?", and two organizations are merged only by a confirmed suggestion, the
  replaced one kept with `replaced_by`.
- An embedding is identified by its entry and its model.
- An attachment is identified by its content hash, so the same file in several
  mails is read once.

Not built yet: [#4](https://github.com/Nebensound/fundus/issues/4).

## Employment

People change employers, and their old mails must stay with the employer of the
time. `works_for` carries the role and the time it was observed: `since` and
`until` follow from the first and the last entry whose signature shows it, so
they are observations, not contract dates. A person seen with a new
organization gets a new edge, and the old one ends. The edge is made by rule
when the domain of the address belongs to the organization without doubt, and
by suggestion when only a signature shows it. The company field of the contact
follows the current edge only by suggestion. Not built yet:
[#13](https://github.com/Nebensound/fundus/issues/13).

## Embeddings

The vectors of one model cannot be compared with those of another, so each
entry has one embedding per model, with a vector index per model. When the
embedding model changes, the new model works through the backlog while search
keeps using the old one; search switches when every entry has its new
embedding, and the old vectors are deleted then. They are a means of
computation, not knowledge or a decision, so deleting them keeps the rule of
[history](#history). An embedding is computed from the original text and the
summary, so search works in both languages. Not built yet:
[#11](https://github.com/Nebensound/fundus/issues/11).

## Edges

| Edge         | From → to                                                                             |
| ------------ | ------------------------------------------------------------------------------------- |
| `has`        | `person` → `identifier`, `organization` → `identifier`                                |
| `works_for`  | `person` → `organization`, with `role`, `since` and `until`                           |
| `sends`      | `identifier` → `entry`                                                                |
| `receives`   | `entry` → `identifier`, with `role`: `to`, `cc`, `bcc`, later `attendee` and the like |
| `mentions`   | `entry` → `organization`, `document`, `appointment`                                   |
| `answers`    | `entry` → `entry`                                                                     |
| `confirms`   | `entry` (calendar) → `appointment`                                                    |
| `replaces`   | `appointment` → `appointment`                                                         |
| `belongs_to` | `entry` → `matter`                                                                    |
| `part_of`    | `matter` → `topic`, `entry` → `topic`, `topic` → `topic`                              |
| `follows`    | `matter` → `matter`                                                                   |

Not built yet: [#4](https://github.com/Nebensound/fundus/issues/4); `answers`
with [#9](https://github.com/Nebensound/fundus/issues/9), `belongs_to` and
`part_of` with [#20](https://github.com/Nebensound/fundus/issues/20) and
[#23](https://github.com/Nebensound/fundus/issues/23), `follows` with
[#49](https://github.com/Nebensound/fundus/issues/49).

## Provenance

Every edge carries where it came from:

- `origin`: `rule`, `model` or `confirmed`.
- `confidence`: a number from 0 to 1 for an edge a model made.
- `model` and `schema_version`: which model, against which schema.
- `at`: when it was made.
- `suggestion`: for a confirmed edge, the suggestion it came from.

## History

There are two layers: the sources, which hold the content, and the database,
which holds everything fundus derives from them, with its provenance and its
history. There is no separate event log.

- An edge is never deleted, except by `fundus forget` (see
  [when a source is gone](SOURCES.md#when-a-source-is-gone)). A corrected or re-extracted edge gets `valid_until`
  and `replaced_by`, and the new edge stands beside it. Reads show valid edges
  unless asked for history.
- A suggestion stays after it is answered, with the answer and its time. The
  suggestions are the history of the user's decisions.
- A new extraction replaces only edges with `origin = model`. What the user
  confirmed or corrected stays.

The database is therefore not a cache that can be rebuilt cheaply: losing it
loses weeks of model time and every decision. It is backed up regularly. Not
built yet: [#5](https://github.com/Nebensound/fundus/issues/5),
[#40](https://github.com/Nebensound/fundus/issues/40).

## Amounts

Amounts and due dates make "what is still open" answerable and let a payment
settle an invoice later ([#35](https://github.com/Nebensound/fundus/issues/35)).

- An amount is stored with its currency and as net, gross or unclear.
- An amount counts in a sum only when it comes from structured invoice data
  (ZUGFeRD, XRechnung) or was confirmed. An amount read from text alone helps
  search, but is never added up.

Not built yet: [#4](https://github.com/Nebensound/fundus/issues/4),
[#10](https://github.com/Nebensound/fundus/issues/10).

## Appointments

An appointment is what an entry says about a date, not the calendar. When the
calendar is read ([#27](https://github.com/Nebensound/fundus/issues/27)), the
calendar entry `confirms` the appointment, by rule when time and people match and
by suggestion otherwise. A moved or cancelled appointment does not change: the
entry that moves it brings a new appointment that `replaces` the old one. So a
difference between mail and calendar, and an agreed date with no calendar entry,
become visible.

## Visibility

Extraction and storage are local, but the MCP server serves Claude, a model in
the cloud. What it may hand out is set per entry:

| Visibility | The MCP server hands out                                                      |
| ---------- | ----------------------------------------------------------------------------- |
| open       | Summary and entities; the original on request.                                |
| metadata   | That the entry exists: its time, the people involved, its matter. No content. |
| closed     | Nothing. The entry is invisible to the server and reachable only locally.     |

- An entry inherits its visibility from its source and account, as the
  configuration sets it. A new source is `closed` until its user releases it.
- A single entry, person, matter or topic can be closed by hand, such as
  everything about taxes, a bank or health. The stricter setting wins.
- The server records what it handed out and when.
- The command line is local and shows everything.

Not built yet: [#4](https://github.com/Nebensound/fundus/issues/4),
[#18](https://github.com/Nebensound/fundus/issues/18).

## Time

The point in time of an entry is what its source means by it: for mail the
`Date` header, and the time of receipt only where that header is missing or
cannot be read. Times are stored in UTC.

## Schema versions

Each entry and each edge names the schema version it was made with.

The extraction reads only what an entry adds: for a reply, the text without the
quoted history, with the summary of the entry it answers as context that is not
extracted again. So a number quoted in ten replies hangs only on the entry it
first appeared in.

The summary is written in the language the configuration names: a fixed
language, German by default, or the language of the original. Proper names,
numbers, product names and quotations stay as they are in the original. The
language of the original is kept on the entry.

The extraction returns, beside the types of the schema, a free field `other`.
What keeps appearing there becomes the next type. A new schema version does not
send every entry through the model again: full text and embeddings select the
entries that can contain the new type, and only those are extracted again,
through the backlog, so that new entries still come first, and replace only
the edges a model made. Not built yet:
[#10](https://github.com/Nebensound/fundus/issues/10),
[#26](https://github.com/Nebensound/fundus/issues/26).

## Matters

A matter has a title, a summary, its open points and a state. The model writes
title, summary and open points with `origin = model`; what the owner changes by
hand, the model does not change again.

### Assignment

A new entry is assigned in two steps, so that its cost does not depend on how
old or large a matter is:

1. Without a model: the vector index and the people involved give the few
   matters that come into question.
2. The model chooses among those candidates, or none.

A single entry opens no matter. It stays loose until a second entry belongs
with it. An unsure choice becomes a [suggestion](#suggestions). Assignment does
not depend on the order in which entries arrive. Not built yet: [#20](https://github.com/Nebensound/fundus/issues/20).

### Summary

The summary tells how the matter went. It is written forward from the previous
summary and the new entry alone, never from the whole history. Each summary
names the entries it covers; an earlier summary is replaced, not deleted (see
[history](#history)). Not built yet: [#21](https://github.com/Nebensound/fundus/issues/21).

### Open points

What is open is not left in the text of the summary. Each open point is a
record of its own:

| Field        | Holds                                          |
| ------------ | ---------------------------------------------- |
| `what`       | What is owed, in a few words.                  |
| `owed_by`    | The person who owes it.                        |
| `owed_to`    | The person it is owed to.                      |
| `since`      | The entry it arose from.                       |
| `due`        | A date, where one was named.                   |
| `settled_by` | The entry that settled it, once it is settled. |

So what the owner owes, what the owner waits for and since when, and what
falls due can be asked across all matters. A settled point stays. A point can
be settled or struck by hand. Not built yet: [#48](https://github.com/Nebensound/fundus/issues/48).

### Order of arrival

The backlog is worked from today into the past, so entries of a matter can
arrive in reverse. Summary and open points are formed in the order of time
only:

- A newer entry is written forward as above.
- An older entry marks the matter as stale. Its summary and open points are
  then rebuilt from the short summaries of its entries in the order of time,
  in sections for a long matter, never from the originals.
- The rebuild has low priority and waits until no older entry has arrived for
  a while, so a matter that is still filling up is not rebuilt entry by entry.
- A stale matter says so: its summary is incomplete until the rebuild is done.

Not built yet: [#21](https://github.com/Nebensound/fundus/issues/21).

### State

The state of a matter is computed from its last entry and its open points. No
model decides it, and there is no suggestion for it:

| State   | Meaning                                               |
| ------- | ----------------------------------------------------- |
| active  | An entry arrived within the period.                   |
| stalled | No entry within the period, and open points are left. |
| dormant | No entry within the period, and nothing is open.      |

Stalled is what was left lying: what the owner waits for, and what the owner
promised and did not deliver. The period is configuration, sixty days by
default, and can differ per topic, so that a project with long pauses does not
keep showing as stalled. An open point past its due date makes its matter
stalled at once. Any new entry makes a matter active again. Not built yet:
[#22](https://github.com/Nebensound/fundus/issues/22).

### Closing

Quiet is not done. Closed is a fourth state and the only one that is not
computed: a matter is closed by its owner, directly or through a confirmed
suggestion, and closing can be undone.

- fundus suggests closing when every open point is settled and a closing
  signal is there, such as a paid invoice, an acceptance or an explicit
  statement. Quiet alone never suggests it.
- An entry that fits a closed matter is not added to it. It raises the
  suggestion to reopen the matter or to start a new one, so that this year's
  service does not become an appendix of the one two years ago.

Not built yet: [#49](https://github.com/Nebensound/fundus/issues/49).

### Chains

A matter can follow another: an order follows an offer, a complaint follows
the order. `follows` is the only relation between matters. It is made by rule
when the owner starts a new matter from a closed one, and by suggestion
otherwise. The summary of the earlier matter is context for the new one, as the
summary of the answered entry is for a reply. Not built yet: [#49](https://github.com/Nebensound/fundus/issues/49).

### Boundaries

A matter has a clear subject and mostly the same people; what fits only loosely
hangs on the topic. A weekly pass over the matters that changed suggests merges
and splits. Boundaries are expected to feel off at first and to settle with
corrections. Not built yet: [#24](https://github.com/Nebensound/fundus/issues/24).

## Topics

Topics form a tree: a topic can be part of one other topic, such as the heating
of a house. Depth is not limited; a new topic may stand at the top first and be
moved later, which changes one edge.

A matter hangs on the most specific topic that fits and is found through every
topic above it. A matter can be part of several topics, such as an invoice that
belongs to a building project and to the taxes of its year; each further topic
is a suggestion of its own, so that matters do not spread everywhere. For
[visibility](#visibility), the strictest of its topics wins. Not built yet:
[#23](https://github.com/Nebensound/fundus/issues/23).

### Where topics come from

- The folders and similar orders of a source are hints. fundus asks once per
  folder whether it is a topic: of that name, of another name, or none, as for
  an inbox. A confirmed folder becomes a rule: a matter whose entries lie
  mostly in it is part of its topic, without a model. The hierarchy of the
  folders gives the parent topics.
- The model suggests a new topic only when several matters gather around
  something that has none.
- The owner can create a topic by hand at any time.

No topic exists that the owner did not create or confirm. Not built yet:
[#50](https://github.com/Nebensound/fundus/issues/50).

## Suggestions

Whatever the tool is unsure about becomes a suggestion: an identifier that
probably belongs to a person, a new contact from a signature, an entry that
probably belongs to a matter, two matters to merge.

| Answer  | Effect                                                                                                       |
| ------- | ------------------------------------------------------------------------------------------------------------ |
| yes     | Applied to the graph and, where it concerns a person, to macOS Contacts.                                     |
| correct | The subject is replaced by the correction, which counts as confirmed; the original subject never comes back. |
| no      | Rejected for its subject with exactly this evidence (see [rejection](#rejection)).                           |
| later   | Stays open.                                                                                                  |

Every answer stays with its suggestion and is what later assignments learn
from. Not built
yet: [#14](https://github.com/Nebensound/fundus/issues/14). Where suggestions
are answered day to day is open
([#15](https://github.com/Nebensound/fundus/issues/15)); the command line comes
first ([#16](https://github.com/Nebensound/fundus/issues/16)).

### What is written directly

What decides between writing and suggesting is what a mistake costs, not the
confidence a model states, since that number is poorly calibrated.

- **Written by rule**, without a model and without a suggestion, only where the
  rule is sure: an identifier of a contact, a reply chain, an unambiguous
  domain of an organization, a subdomain mapped to its main domain.
- **Written by the model**, with `origin = model`, visible as a model's
  statement and correctable at any time: the summary, `other`, the language,
  mentions of organizations, documents and appointments, amounts and due dates
  (which count in sums only once confirmed, see [amounts](#amounts)).
- **Always a suggestion**, because a mistake spreads or reaches outside:
  assigning an identifier to a person or an organization, a new person or
  contact, a role or group, `works_for` from a signature, merging or splitting
  organizations or matters, an unsure assignment to a matter.

Open suggestions are ordered by use: the number of entries that hang on the
answer. The address two hundred mails came from stands first, the address seen
once last. Not built yet:
[#14](https://github.com/Nebensound/fundus/issues/14),
[#16](https://github.com/Nebensound/fundus/issues/16).

### Rejection

A suggestion has a subject, such as "address X belongs to person Y", and its
evidence: the entries it came from, each with its kind. The kinds are fixed:
reply chain, same signature, same domain, same phone number, mention in the
text, and the like.

A rejection holds for the subject with the kinds of evidence it had. The
suggestion comes back

- when evidence of a kind it did not have arrives, such as a reply from exactly
  that address after a rejection on a similar signature;
- after a period the configuration names, one year by default, which can also
  be "never".

More evidence of a kind it already had does not bring it back. Not built yet:
[#14](https://github.com/Nebensound/fundus/issues/14).

## People and Contacts

macOS Contacts is the complete set of people: every person is a contact, and
every contact is a person whose mail addresses and phone numbers are its
identifiers, so most senders are known before a model runs. Not built yet:
[#12](https://github.com/Nebensound/fundus/issues/12).

An identifier that no contact holds is resolved by rule where the rule is sure
(a reply chain with a known person) and otherwise through a suggestion. Nothing
unsure is linked without a confirmation. An identifier without a name stays
loose and is not suggested as a person until it recurs or a signature names
it. A system sender (`noreply@` and the like) never becomes a person; it stays
an identifier of its organization. Not built yet:
[#13](https://github.com/Nebensound/fundus/issues/13).

A confirmed new person is created as a contact, and a confirmed change to a
person is written to its contact. The model never writes to Contacts; a contact
changed in the meantime is not overwritten. Not built yet:
[#17](https://github.com/Nebensound/fundus/issues/17).

### The owner

The graph belongs to one person, and fundus has to know which, to tell sent
from received and to say who is waiting for whom. The owner is the person
behind "My Card" in macOS Contacts; every address and number on that card is
one of the owner's identifiers. The owner is an ordinary `person`; the graph
only records which one.

- The addresses of the configured mail accounts are the owner's by rule. Where
  the card lacks one, fundus suggests adding it.
- An unknown sender address in one of the owner's sent folders, such as an
  alias or an old address, becomes the suggestion that it is the owner's too.
- Whether an entry was sent or received is not stored. It follows from the
  edges: `sends` from one of the owner's identifiers. A note the owner mails
  to themselves is both.

Not built yet: [#12](https://github.com/Nebensound/fundus/issues/12),
[#13](https://github.com/Nebensound/fundus/issues/13).

### Groups

Contacts are grouped on two axes:

- **Circles** are the groups a person keeps for the parts of their life: a
  class, a club, the family. fundus reads them and never changes them.
- **Roles** say what someone is to the person: to start, Kunden, Lieferanten,
  Behörden & Verwaltung, Dienstleister, Handwerker, Mieter & Gäste. The list is
  configuration. A role is confirmed with the suggestion that creates the
  contact, and given to an existing contact only by suggestion.

Every contact fundus creates is also in the group `fundus`, which shows where it
came from and lets it be hidden. Groups exist only in the iCloud account of
Contacts, so fundus creates contacts there. A group orders contacts; it does
not hide them from search. Not built yet:
[#17](https://github.com/Nebensound/fundus/issues/17).
