# Portable records

Store records in a customer-selected local project folder. NAS synchronization and analytics dashboards are optional destinations, not prerequisites. Use safe local identifiers for filenames; never use untrusted account names as paths. Keep credentials and login cookies out of records. Preserve original assets and earlier observations. Record timestamps with UTC offset and timezone.

## Account rules template

```json
{
  "schema_version": 1,
  "platform": "example-platform",
  "account_id": "example-account",
  "revision": 1,
  "confirmed_at": null,
  "language": "zh-CN",
  "audience": null,
  "copy_rules": [],
  "cover_rules": [],
  "required_topics": [],
  "forbidden_claims": [],
  "collection": null,
  "authorization": {
    "mode": "draft_only",
    "source": null,
    "content_scope": null,
    "allowed_actions": [],
    "visibility": null,
    "timezone": null,
    "expires_at": null,
    "exclusions": []
  }
}
```

The sample is deliberately unapproved. `null` is unknown or unspecified, never an inferred permission. Save as `accounts/<local-id>/rules-v001.json`; reference this revision in each content package. Modes are `draft_only`, `confirm_each`, or `standing`; the label alone never grants authority. No expiry specified by the user is different from an unreadable or unknown expiry; resolve ambiguity from the source.

## Publication receipt

Keep one record per platform/account/content ID and append subsequent observations:

- Content ID, asset path and SHA256; account ID and rules revision.
- Approved copy, required/proposed/actually selected topics and collection.
- Asset-specific source, rights and AI declarations with evidence or explicit unknowns.
- Authorization source and scope; intended visibility and schedule with timezone.
- Actual state: `drafted`, `uploaded`, `scheduled`, `processing`, `published`, `failed`, or `unknown`.
- Platform draft/post ID, URL, observation timestamp and evidence location.
- Failure or uncertainty, last verified action, and next action.

After a timeout, use `unknown` and inspect the same draft/post before retrying. A publish click is not proof of publication. If only creator-backend status is visible, say so; public visibility remains unverified. Never create another post merely because the receipt is missing.

## Metrics snapshot and handoff

Use a new folder for each observation, such as `content/<local-id>/snapshots/<timestamp>/`. Include a report and a machine-readable record containing:

- Schema version, platform/account/content ID, post URL.
- Published time, observed time, timezone and evidence source (`creator_backend`, `public_page`, `user_report`, or other accurately named source).
- Native metric names, values and units. Missing values are `null`, with per-field reasons; zero requires actual observed zero.
- Collection method and evidence files. Hash the actual files after they are finalized. Do not hash credentials or export private browser state.
- Snapshot classification: cumulative baseline or comparison, plus prior snapshot ID if comparable.

Only compare the same account/post and metric definition across actual elapsed intervals. Different view definitions stay separate. Missing video-channel data must not become zero or be estimated from other platforms. A cumulative snapshot is not a 24-hour result without matching observation times.

For optional NAS/Hub transfer: preserve the immutable source, verify destination file set and SHA256, record transfer completion in a separate receipt. Never rewrite the source report merely to replace “pending sync”; it would invalidate its original hashes. Hub import and visible dashboard verification are separate states from NAS archival. Do not claim an integration exists without testing it.
