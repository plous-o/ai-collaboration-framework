# Team Notes Search PRD v1.1 Candidate

## Goal

Enable team members to find existing notes by keyword, author, and recency without browsing folders manually.

## Primary User

Team members who read or reuse shared notes. Admin-only search controls are out of scope for this Candidate.

## Search Scope

In scope:

- Note title.
- Note body.
- Author name.
- Updated date.

Out of scope:

- Attachments.
- Comments.
- Deleted notes.

## Requirements

1. Users can search title and body text from a single search field.
2. Users can filter results by author.
3. Users can sort results by most recently updated.
4. Results must show title, author, updated date, and a short matching excerpt.
5. Users without permission to view a note must not see it in results.

## Success Metrics

- Median search-to-open time is under 20 seconds in usability testing.
- At least 80% of test users find a known note within two searches.

## Non-Goals

- Attachment search.
- Semantic search.
- Admin analytics.
