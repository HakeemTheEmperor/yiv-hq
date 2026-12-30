# 1. Record architecture decisions

- **Status:** accepted
- **Date:** 2026-12-30

## Context

YIV is being built fast, with several non-obvious choices (per-year roadmaps, a correction-mark motif, a required-theme table, GitHub OAuth from day one). Six months from now the *why* behind each will be easy to forget.

## Decision

Keep a lightweight Architecture Decision Record (ADR) per significant choice, numbered and append-only, in `decisions/`. A decision is never edited to say something different — if it changes, a new ADR supersedes it and links back.

## Format

Each ADR: Context (the forces at play), Decision (what we chose), Consequences (what it buys and costs), and — where useful — Alternatives considered.

## Consequences

A small writing cost per decision, in exchange for a durable record that onboards future-you (and any collaborator) without an archaeology dig through git history.
