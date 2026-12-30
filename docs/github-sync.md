# GitHub auto-sync (future plan)

Deferred to v1.5. The feature that turns YIV from a manual journal into something that fills itself.

## Goal

Auto-populate the **contributions** record (and owned-project activity) from GitHub, so the user's open-source trail logs itself.

## Approach

### Tier 1 — OAuth + scheduled GraphQL sync (build first)

- The user is already signed in via GitHub OAuth (`decisions/0005`). Capture and store the provider token with the scopes needed.
- Poll the GraphQL **`contributionsCollection`** object for a username + date range: it returns pull-request, issue, and commit contributions grouped by repository — effectively the "projects I contribute to" section, no scraping.
- Run on a schedule (nightly is plenty for a year-recorder). Map results onto a `contributions` table keyed to the `user → year` spine. Dedup on (repo, PR number).

### Tier 2 — GitHub App + webhooks (later)

- For repos the user **owns** ("projects I build"), a GitHub App with webhooks gives real-time updates (push, release). More setup; defer.

## Caveats

- **Private contributions** only appear if the user enables "include private contributions" and the token has scope.
- Commit-level detail from repos the user isn't a member of is limited. Public PRs (the OSS trail) are fully available.
- The Events API is capped (~90 days / 300 events) — `contributionsCollection` is the right source, not Events.

## New table (when built)

A `contributions` table hanging off `users`/`roadmaps`; does not change the v0 roadmap tables.
