# fundus

A personal knowledge graph over mail, contacts and further sources. fundus
knows where something is, what it says and what belongs together, without
copying the sources: they stay where they are and stay the truth.

## Status

Specification only. Nothing is built yet; every part of the specification that
is not built names the issue that builds it. The work is planned in
[milestones](https://github.com/Nebensound/fundus/milestones), starting with
[Mail into the graph](https://github.com/Nebensound/fundus/milestone/1).

## Specification

The documentation is the specification. Where it and the code disagree, the
code is wrong, unless the same change corrects the documentation on purpose.

- [Architecture](docs/ARCHITECTURE.md): purpose, principles, components,
  processing, runtime and security.
- [Data model](docs/DATA_MODEL.md): entries, matters, topics, people,
  provenance, the event log, schema versions and suggestions.
- [Sources](docs/SOURCES.md): what is read, and whether it is referenced or
  copied.

## Users and languages

fundus has one user, its owner, who works with it on the command line and
through Claude. Its user-facing text (command output, help, messages) is in
German. Code, documentation, logs, issues and commits are in English.

## Development

fundus is written in Rust and follows the
[Nebensound coding guidelines](https://github.com/Nebensound/coding-guidelines).
It is checked, built and released by the
[central pipeline](https://github.com/Nebensound/pipeline). Contributors and
assistants start with [AGENTS.md](AGENTS.md).
