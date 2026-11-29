# 1. Record architecture decisions

Date: 2026-11-29

## Status

Accepted

## Context

Without a written record, a new maintainer, or the same maintainer a year later, cannot easily see why this
repository is the way it is. The GDS Way and the estate recipe in
[github-repos-asset-catalogue](https://github.com/cyberdudeuk/github-repos-asset-catalogue) both ask for decisions
to be written down where the code lives.

## Decision

Record each significant decision as a short numbered Markdown file in `docs/adr/`, with the same four parts as this
one: status, context, decision and consequences. Number files in order and never reuse a number. When a decision is
replaced, mark the old record as superseded and link to the new one.

## Consequences

- Each decision has one place to point to in reviews and issues.
- A decision takes a few minutes to write down; small, reversible choices do not need a record.
