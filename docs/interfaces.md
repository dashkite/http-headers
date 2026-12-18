# HTTP Headers Interfaces

This document defines the architectural boundaries for `@dashkite/http-headers`.
For complete signatures and parameter descriptions, read [Reference](reference.md) and [README](../README.md).

## Public Interface

The public interface contains the header parser and formatter namespaces exported to external consumers via `@dashkite/http-headers`.
Callers and raw HTTP header strings at this boundary are untrusted.
Public entry points MUST validate header grammar and structural descriptor preconditions, failing fast by throwing an `Error` on malformed syntax or invalid input descriptors.

- [`Authorization`](reference.md#authorization): Processes HTTP `Authorization` request headers via `Authorization.parse` (backed by a `@dashkite/scan` state machine) and `Authorization.format`, converting between header text and `{ scheme, token }` or `{ scheme, parameters }` credential records.
- [`WWWAuthenticate`](reference.md#wwwauthenticate): Processes HTTP `WWW-Authenticate` response headers via `WWWAuthenticate.parse` and `WWWAuthenticate.format`, converting between comma-delimited challenge strings and arrays of `{ scheme, token }` or `{ scheme, parameters }` challenge descriptors.
- [`Link`](reference.md#link): Processes HTTP `Link` header fields via `Link.parse` and `Link.format`, converting between comma-delimited link-value text and arrays of `{ uri, parameters }` link records with automatic parameter quoting.
- [`Accept`](reference.md#accept): Re-exports `Accept` (`parse`, `format`, `make`) from `@dashkite/media-type` for proactive content-negotiation header parsing and serialization.
- [`ContentType`](reference.md#contenttype): Re-exports `MediaType` as `ContentType` (`parse`, `format`) from `@dashkite/media-type` for entity media-type header parsing and serialization.

## Internal Interfaces

Internal interfaces represent cross-module boundaries shared among header parsers and formatters inside `src/`.
Callers at these boundaries are trusted.
These combinators and helpers operate on contract trust and MUST NOT duplicate defensive runtime guards.

- **ABNF Lexical and Grammar Combinators (`src/common.coffee`)**:
  - Whitespace and character-class primitives: `sp`, `htab`, `ows`, `bws`, `vchar`, `obsText`, `dquote`, `tchar`.
  - Quoted-string and token combinators: `quotedPair`, `qdtext`, `quotedString`, `token`, `token68`.
  - Header structure combinators: `authParam`, `authScheme`, `commaDelimited`, `credentials`, `semicolonDelimited`, `parameter`, `parameterList`, `uriReference`.
- **Shared Credential Formatter (`src/authorization.coffee`)**:
  - `format`: Consumed internally by `src/www-authenticate.coffee` to serialize individual challenge descriptors before joining multiple challenges into a single `WWW-Authenticate` header string.

## Boundary Evolution

Boundaries are fluid during active development.
Authors MAY adjust boundaries between internal and public categories provided they update the Contract Triad in lockstep:
1. Update Code: Add boundary precondition validation when promoting an internal symbol to public, or remove redundant defensive guards when demoting a public symbol to internal.
2. Update Tests: Add or update boundary rejection tests and postcondition assertions in the corresponding test module.
3. Update Documentation: Update both `docs/interfaces.md` and `docs/reference.md`.
