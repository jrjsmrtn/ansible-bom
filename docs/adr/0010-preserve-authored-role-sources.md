# 10. Preserve Authored Role Sources During Projection

Date: 2026-12-31

## Status

Proposed

## Context

[Issue #25](https://github.com/jrjsmrtn/ansible-bom/issues/25) identified a difference between
the role source recorded by the parser and the one ansible-core 2.20.0 uses. In particular,
a GitHub URL in a mapping may imply git even though the author omitted `scm`. A bare string
containing that same URL has no such inference. Rewriting one form as the other can therefore
change how a subsequent install interprets the source.

## Decision

Use the effective source and SCM for analysis. Preserve the author's original role string or
the mapping's `src` and `scm` for `lock --requirements -r`. Keep the collection fields separate.

| Alternative | Consequence |
|---|---|
| Store only the original fields | Each caller must reimplement SCM parsing. |
| Store only the effective fields | Projection cannot tell which SCM the operator specified. |

## Consequences

An unversioned GitHub role with an explicit install name can now be identified as a mutable
git source even when the name itself is a plain identifier. The projection uses the role key
`src` and keeps any SCM prefix intact. This records the declaration only. It provides no
evidence about the origin or integrity of the installed files.
