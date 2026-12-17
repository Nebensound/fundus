# Sources

This document is part of the specification of fundus (see the
[README](../README.md)). It names the sources fundus reads and how each is
treated. Where it describes something that is not built yet, a marker names the
issue that builds it. Nothing is built yet.

## Reference or copy

Every source becomes [entries](DATA_MODEL.md#nodes). What the entry keeps of the
content depends on the source:

- **Referenced**: the source stays reliably reachable and searchable. The entry
  keeps source, source id, time, people, entities, summary and embedding; the
  full text is fetched from the source when needed.
- **Copied**: the source is fleeting or cannot be searched well. The entry also
  keeps the text, or the transcript of audio.

Where something happens is what counts: a pull request with its description is
an entry, each single commit is not.

## When a source is gone

A deleted mail, a removed file or a cancelled event leaves an entry whose
reference leads nowhere. The entry stays, marked as gone with the time fundus
noticed it: its summary, its entities and its place in a matter are the memory,
and tidying a mailbox must not tear holes into matters. Only the original can
no longer be opened, and fundus says so.

- A mail is gone only when every location of it is gone. Moving it between
  folders is not deleting it.
- An entry that was only filtered, such as a newsletter, is removed when its
  source is gone. Nothing was derived from it.
- `fundus forget` removes an entry and everything that hung on it alone. It is
  the one place where fundus deletes instead of replacing, and only on its
  owner's word.

Not built yet: [#51](https://github.com/Nebensound/fundus/issues/51).

## Overview

| Source                    | Treatment                                 | Milestone                  |
| ------------------------- | ----------------------------------------- | -------------------------- |
| Mail                      | referenced                                | Mail into the graph        |
| macOS Contacts            | source of people, written on confirmation | Mail into the graph        |
| Claude chats              | summary copied, chat referenced           | Access for Claude          |
| Calendar                  | referenced                                | Calendar, code and paper   |
| GitHub pull requests      | referenced                                | Calendar, code and paper   |
| Letters and files         | text copied, file referenced              | Calendar, code and paper   |
| iMessage                  | copied                                    | Messages, voice and photos |
| WhatsApp and Telegram     | copied, access open                       | Messages, voice and photos |
| Voicemail and voice memos | transcript copied, audio referenced       | Messages, voice and photos |
| Photos                    | description copied, photo referenced      | Messages, voice and photos |

The milestones are listed on
[GitHub](https://github.com/Nebensound/fundus/milestones).

## Mail

Every IMAP account that mailctl reaches, read without changing a flag: mailboxes
are selected read-only and messages fetched without marking them as read. The
source id is the Message-ID; a mail without one gets a stable fallback id. The
same mail in several accounts or folders is one entry with every location (see
[identity](DATA_MODEL.md#identity)). Not built yet:
[#7](https://github.com/Nebensound/fundus/issues/7).

### Attachments

What matters often stands in the attachment, not in the mail. Attachments are
treated by kind, and none is copied: the graph keeps the reference (the mail,
the position of the attachment and its content hash).

- Noise is skipped by rule: inline images, signature logos, vCards and calendar
  files. Name and type of every attachment stay listed on the entry.
- PDFs and office documents are read: their text, or OCR where a PDF has no
  text layer. What is a document (an invoice, an offer, a contract) becomes a
  `document` the mail `mentions`.
- Structured invoices (ZUGFeRD, XRechnung) are read without a model. They are
  the sure source of [amounts](DATA_MODEL.md#amounts).
- The same attachment in several mails is recognised by its content hash and
  read once.

Not built yet: [#47](https://github.com/Nebensound/fundus/issues/47).

## Contacts

macOS Contacts, read through the Contacts framework, which needs the privacy
permission once. Each contact is a person with its identifiers (see [People and
Contacts](DATA_MODEL.md#people-and-contacts)) and its circles; fundus adds new
contacts and role groups on confirmation ([groups](DATA_MODEL.md#groups)). Not
built yet:
[#12](https://github.com/Nebensound/fundus/issues/12),
[#17](https://github.com/Nebensound/fundus/issues/17).

## Claude chats

At the end of a chat, Claude files what was discussed, what was decided and what
is left open, with the link to the chat, through the MCP server. The transcript
is not copied. Not built yet:
[#19](https://github.com/Nebensound/fundus/issues/19).

## Calendar

The macOS calendars, read-only. An event gives time, place and attendees and
anchors the matters around a meeting. Not built yet:
[#27](https://github.com/Nebensound/fundus/issues/27).

## GitHub pull requests

The pull requests of the configured repositories, read through the API with a
read-only token: title, description, author, reviewers and link. Commits,
issues and comments are left out. Not built yet:
[#28](https://github.com/Nebensound/fundus/issues/28).

## Letters and files

Scanned letters and filed documents (tax, contracts, data sheets) in watched
folders. The text comes from the PDF, or from OCR where it has none, as for
[attachments](#attachments); the file is
referenced by path and hash, so a moved file is recognised. Not built yet:
[#29](https://github.com/Nebensound/fundus/issues/29).

## iMessage

The local message database, read-only. A burst of messages becomes one entry.
Not built yet: [#31](https://github.com/Nebensound/fundus/issues/31).

## WhatsApp and Telegram

There is no reliable local access on macOS. How the messages are reached, or
whether these sources stay out, is open:
[#32](https://github.com/Nebensound/fundus/issues/32).

## Voicemail and voice memos

Transcribed locally, German first; the transcript is copied, the audio
referenced. No audio leaves the machine. Not built yet:
[#33](https://github.com/Nebensound/fundus/issues/33).

## Photos

The photo library, read-only. A local model describes what is on a photo, such
as a site, a nameplate or a meter reading; time and place come from the photo.
Screenshots and duplicates are left out by rule. No photo leaves the machine.
Not built yet: [#34](https://github.com/Nebensound/fundus/issues/34).

## Later sources

Worth having, not ready yet:

- bank transactions, which link invoice, letter and mail and show that a matter
  is settled ([#35](https://github.com/Nebensound/fundus/issues/35));
- orders and parcel tracking
  ([#36](https://github.com/Nebensound/fundus/issues/36));
- devices as nodes of their own, with serial number, manual, warranty, faults
  and services ([#37](https://github.com/Nebensound/fundus/issues/37));
- faults and outages from Home Assistant, never measurements
  ([#38](https://github.com/Nebensound/fundus/issues/38));
- a coarse location history
  ([#39](https://github.com/Nebensound/fundus/issues/39)).

Business systems such as a planning tool or accounting belong to a tool for a
team, not to the personal graph.

## Left out

Browser history, single measurements and single commits: they add noise, not
meaning.
