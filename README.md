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
  identity, provenance, history, schema versions, suggestions and contacts.
- [Sources](docs/SOURCES.md): what is read, and whether it is referenced or
  copied.

## Users and languages

fundus serves one German-speaking person, who runs it on their own Mac and
works with it on the command line and through Claude. Its user-facing text (command output, help, messages) is in
German. Code, documentation, logs, issues and commits are in English.

## Development

fundus is written in Rust and follows the
[Nebensound coding guidelines](https://github.com/Nebensound/coding-guidelines).
It is checked, built and released by the
[central pipeline](https://github.com/Nebensound/pipeline). Contributors and
assistants start with [AGENTS.md](AGENTS.md).

## Licence

fundus is licensed under the [European Union Public Licence 1.2](LICENSE)
(EUPL-1.2). The code is public; the data it reads is stored and processed on
the machine it runs on, and leaves it only where its user has released a source
to Claude (see [visibility](docs/DATA_MODEL.md#visibility)).
