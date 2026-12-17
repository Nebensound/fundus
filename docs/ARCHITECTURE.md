# Architecture

This document is part of the specification of fundus (see the
[README](../README.md)). It describes what fundus is for, the parts it is built
from, how an entry is processed and where it runs. Where it describes something
that is not built yet, a marker names the issue that builds it. Nothing is
built yet.

## Purpose and boundaries

Information that concerns one person is spread over many places: several
mailboxes, messages, messengers, voicemail, files, letters and repositories.
fundus answers two questions across all of them:

1. **Where was it?** Find something without knowing on which channel it
   arrived, by person, by term or by a question such as "what happened with the
   heating last winter".
2. **How did it go?** Follow a matter that runs over months or years, with long
   pauses and across channels, as one history.

fundus is personal: private matters and work in one graph, for one person.
The same design may later serve a tool for a team.

fundus is not:

- a copy of all data: it is an index of meaning that knows where things are;
- an archive: the sources stay where they are and stay the truth;
- a writer to its sources, apart from confirmed changes to macOS Contacts.

## Principles

| Principle                            | Meaning                                                                                                                                                                                                    |
| ------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| The sources stay the truth           | IMAP, Contacts, files, GitHub and the rest stay where they are. The graph is derived and can be dropped and rebuilt at any time.                                                                           |
| Meaning, not content                 | The graph holds where something is, when, who was involved, what it is about, a short summary and an embedding. The full text is fetched from the source when needed.                                      |
| Reference before copy                | A source that stays reliably reachable and searchable is referenced. A fleeting or unsearchable one is copied as text (see [Sources](SOURCES.md#reference-or-copy)).                                       |
| The model suggests, a person decides | Unsure assignments and every change to an outside source go through [suggestions](DATA_MODEL.md#suggestions).                                                                                              |
| Traceable                            | Every edge names its [provenance](DATA_MODEL.md#provenance), and a change replaces instead of deleting ([history](DATA_MODEL.md#history)).                                                                 |
| Local and confidential               | Data, credentials and the models that extract and embed stay on own hardware. Content reaches Claude only through the MCP server, within the [visibility](DATA_MODEL.md#visibility) the user has released. |
| Start small, grow from the data      | The schema starts minimal and grows in [versions](DATA_MODEL.md#schema-versions) when the data shows a need.                                                                                               |

## Components

```text
┌──────────────── connectors (one crate each) ────────────────┐
│ mail  contacts  calendar  github  paper  imessage  voice  … │
└──────────────────────────┬──────────────────────────────────┘
                           │ entries and raw text
┌──────────────────────────▼──────── core ────────────────────┐
│ queue → prefilter → clean → extract → embed                 │
│ → people → matters → suggestions                            │
└──────────────────────────┬──────────────────────────────────┘
                           │
          SurrealDB: graph, full-text and vector index
                           │
             ┌─────────────┴─────────────┐
        command line                MCP server
```

The workspace and the command line are not built yet:
[#3](https://github.com/Nebensound/fundus/issues/3).

### Core

`fundus-core` holds the data model with its provenance and history, the queue
and the steps of an entry. It knows nothing of any single source. Not built yet:
[#4](https://github.com/Nebensound/fundus/issues/4),
[#5](https://github.com/Nebensound/fundus/issues/5),
[#6](https://github.com/Nebensound/fundus/issues/6).

### Connectors

One crate per source (`fundus-mail`, `fundus-contacts`, …). A connector reads its
source, delivers entries with a source id and the raw text, and never writes to
its source. The one exception is the Contacts connector, which writes confirmed
changes (see [People and Contacts](DATA_MODEL.md#people-and-contacts)). Which
sources there are, and how each is treated, is in [Sources](SOURCES.md).

### Store

SurrealDB holds the graph, a full-text index and a vector index in one system.
Whether it runs embedded in the process or as a service on the local network
is open:
[#2](https://github.com/Nebensound/fundus/issues/2).

### Command line

The binary `fundus` is how a person works with fundus: `search`, `status`,
`suggestions`, `open`, `forget`, `backup`, `restore`. Not built yet:
[#3](https://github.com/Nebensound/fundus/issues/3).

### MCP server

`fundus-mcp` lets Claude search entries, read entries, people, matters and
topics, follow edges, and file the summary of a finished chat as an entry. It is
reached over a private network only.

Claude is a model in the cloud, so whatever the server hands out leaves the
machine. That is its purpose, and it is bounded: the server hands out only what
the [visibility](DATA_MODEL.md#visibility) of an entry allows, and records what
it handed out, so that the user can see what Claude has seen. Not built yet:
[#18](https://github.com/Nebensound/fundus/issues/18),
[#19](https://github.com/Nebensound/fundus/issues/19).

## Processing

### Order of work

Two queues:

- **New** always goes first: an entry that arrives is processed right away.
- **Backlog** runs when New is empty, per source from today into the past.
  Matters cope with entries that arrive in reverse (see
  [order of arrival](DATA_MODEL.md#order-of-arrival)).

A cursor per source records how far the backlog has come, so a restart
continues where the work stopped and does no entry twice. The graph is useful
from the first day, because what is recent is usually what is searched for. Not
built yet: [#6](https://github.com/Nebensound/fundus/issues/6).

### Steps of an entry

1. **Fetch**, read-only, identified by source and source id (for mail: the
   Message-ID). Not built yet:
   [#7](https://github.com/Nebensound/fundus/issues/7).
2. **Prefilter by rule**: newsletters, notifications and invoice robots are
   recognised without a model and stored with their metadata only, with the
   rule that filtered them. Not built yet:
   [#8](https://github.com/Nebensound/fundus/issues/8).
3. **Clean**: quoted history and signatures removed, mail grouped into threads,
   attachments listed and read by kind (see
   [attachments](SOURCES.md#attachments)). Not built yet:
   [#9](https://github.com/Nebensound/fundus/issues/9),
   [#47](https://github.com/Nebensound/fundus/issues/47).
4. **Extract** against the schema (see [Extraction](#extraction)).
5. **Embed** for search and for finding candidate matters.
6. **Resolve** identifiers to people and assign the entry to matters (see the
   [data model](DATA_MODEL.md#people-and-contacts)).
7. **Record** provenance on every edge; replace, never delete.

### Extraction

A local model reads what the entry adds, with the summary of the entry it
answers as context, and answers against a fixed JSON schema:
the entities of the schema version, a short summary in the configured language
(see [schema versions](DATA_MODEL.md#schema-versions)) and the free field
`other`.
An answer that fails the schema is retried once and otherwise marked failed
with its reason; nothing is written from an invalid answer. Extraction is
local: no content leaves the machine for it. Not built yet:
[#10](https://github.com/Nebensound/fundus/issues/10).

Extraction against a fixed schema is diligence, not reasoning, so a small model
suffices. Which model is open:
[#2](https://github.com/Nebensound/fundus/issues/2).

### Search

`fundus search` takes a question and combines full text and the vector index of
the current embedding model, with filters for source, person and time. Each result names its
source, source id, date and summary, and where to open the original. Not built
yet: [#11](https://github.com/Nebensound/fundus/issues/11).

## Runtime

### Hardware

fundus runs on a Mac of the person it serves. The design holds on the weakest
machine it is meant for: an Intel Mac whose graphics the common inference
runtimes do not use under macOS, so models run on the CPU. There, an extraction
model of about 14B parameters is expected to need 20 to 60 seconds per entry.
That is ample for new entries; a backlog of about 100,000 mails takes weeks,
which the [order of work](#order-of-work) makes acceptable. A Mac with Apple
silicon and 64 GB of memory is several times faster and runs models of 24B to
30B.

### Models and inference

The inference runtime, the extraction model and the embedding model are open,
to be decided on measurements on such an Intel Mac with German text:
[#2](https://github.com/Nebensound/fundus/issues/2).

## Security

- Store and processing run on the person's own hardware, not at a hoster.
- The disk is encrypted (FileVault).
- Access from outside only over a private network such as a VPN, never open to
  the internet.
- Every source is read with credentials that can only read, where the source
  offers them.
- The models that extract, embed, transcribe and describe run locally. A cloud
  model for these steps is an exception for selected, less confidential
  sources only, and only from a provider bound by contract not to store data.
- Content leaves the machine in one way only: through the MCP server, to
  Claude, within the released [visibility](DATA_MODEL.md#visibility). A new
  source is closed until its user releases it.
- The database holds everything fundus derived and every decision of its user;
  it is backed up regularly
  ([#40](https://github.com/Nebensound/fundus/issues/40)). The sources are
  never touched by a restore.
- No real mail, message or contact is committed to this repository, also not
  as a test fixture.
