# FEP-ae0c: Fediverse Relay Protocols: Mastodon and LitePub

**Status:** FINAL · **Type:** informational · **Author:** Steve Bate

## Overview

Relays are intermediary servers in the decentralized Fediverse that facilitate
communication between instances, allowing users to share public content without
requiring actor `following` relationships. They are especially useful for small
instances that want to participate in the wider network as both consumers and
producers of content.

This informational FEP documents the two most common relay styles as they are
currently deployed:

- **Mastodon-style relays** — clients subscribe by sending a `Follow` whose
  `object` is the ActivityStreams `Public` pseudo-collection; messages are
  authenticated with HTTP Signatures and, optionally, Mastodon's nonstandard
  LD Signatures. The relay forwards `Create`, `Update`, `Delete`, and `Move`
  activities.
- **LitePub-style relays** — used by Pleroma-compatible servers. The client
  relay actor is an `Application` with an actor ID ending in `/relay`, follows
  the relay actor (receiving a reciprocal `Follow`), and publishes relayed
  objects via `Announce`.

The document notes that these are not standardized protocols and generally are
not conformant with ActivityPub. It also covers relay server considerations
such as WebFinger and NodeInfo requirements, and details the Mastodon LD
Signature signing and verification procedures.

## Files

- [`fep-ae0c.md`](fep-ae0c.md) — the proposal

## The FEP

- Document: <https://github.com/steve-bate/fep-ae0c-relay-protocols/blob/main/fep-ae0c.md>
- Repository: <https://github.com/steve-bate/fep-ae0c-relay-protocols>
- Discussion: <https://github.com/steve-bate/fep-ae0c-relay-protocols/issues>

## License

This work is released under [CC0 1.0 Universal](LICENSE.md) (public domain dedication).
See [LICENSE.md](LICENSE.md).
