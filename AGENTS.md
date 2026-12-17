# Agents and contributors

This file is the context for everyone who changes this repository, people and
assistants alike. The
[Nebensound coding guidelines](https://github.com/Nebensound/coding-guidelines)
hold here; this file adds what is particular to fundus.

## The specification

The documentation under [`docs/`](docs/) is the specification and comes first:
a change describes the behaviour in the documentation and builds it in the same
pull request. Text that describes something not built yet carries a marker
naming the issue that builds it; the pull request that builds it removes the
marker.

## Terms

| Term       | Meaning                                                                               |
| ---------- | ------------------------------------------------------------------------------------- |
| source     | Where something lives: a mailbox, Contacts, a calendar, a folder.                     |
| entry      | One thing from a source at one point in time. Not "mail": mail is one source of many. |
| identifier | A mail address, phone number or handle. It belongs to a person; it is not the person. |
| matter     | One subject over time, gathering entries from any source.                             |
| topic      | The coarse frame around matters.                                                      |
| suggestion | An unsure decision of the tool, waiting for yes, correct, no or later.                |
| connector  | The crate that reads one source.                                                      |

## Invariants

- Two layers: the sources hold the content and stay where they are; the
  database holds everything derived, with provenance and history, and is
  backed up.
- Connectors read only. The one exception is writing a confirmed suggestion to
  macOS Contacts.
- Nothing unsure is written without a confirmation; it becomes a suggestion.
- Edges and suggestions are never deleted: a change replaces them and keeps
  what held before. A new extraction never replaces a confirmed edge. The one
  exception is `fundus forget`, on the owner's word.
- Every entry and edge names its schema version; every edge names its origin.
- Extraction, embedding and storage are local. Content leaves the machine only
  through the MCP server, within the visibility the user has released; a new
  source is closed until released.
- No real mail, message, contact or photo is committed, also not as a test
  fixture. Fixtures are invented.

## Conventions

- Rust, one crate per component under `crates/`, the core free of any single
  source.
- User-facing text in German; code, documentation, logs, commits, pull requests
  and issues in English.
- Commit messages and pull request titles are Conventional Commits; the title of
  a pull request decides the version.
- One pull request per issue, closing it with `Closes #<number>`.

## Definition of done

The definition of done of the coding guidelines applies. In addition: the
documentation describes what was built, its markers for this issue are gone, and
`nebensound / Check` passes.
