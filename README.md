<div align="center">

# spotyhi_track

**Mirrors the upstream SpotyHi source repository - code, tags and releases - into this repository**

</div>

This repository keeps a complete copy of the upstream project and refreshes
it automatically:

- **every 24 hours** (scheduled GitHub Actions run), and
- **on demand** (`workflow_dispatch`), and
- **whenever the upstream repository sends a change event**
  (`repository_dispatch`, see below).

## What is mirrored

| Upstream | Here |
|---|---|
| Default branch (`main`) - the full source tree | branch `mirror` (force-updated) |
| Every tag | the same tags |
| Every GitHub release (title and notes) | a release with the same tag |
| Release assets | optional, `syncReleaseAssets` in [`sync.config.json`](sync.config.json) |

The workflow itself lives on `main`, so the mirror is kept on its own branch
and a sync never overwrites the automation.

## Configuration

Edit [`sync.config.json`](sync.config.json):

```json
{
  "upstream": { "repository": "kushagrasinghx/BitChord", "defaultBranch": "main" },
  "mirrorBranch": "mirror",
  "syncTags": true,
  "syncReleases": true,
  "syncReleaseAssets": false
}
```

Point `upstream.repository` at whichever repository is the source of truth
(for example a `SpotyHi/SpotyHi-Mobile-Android`-style repo). Set
`syncReleaseAssets` to `true` to also copy the release binaries (they can be
large, and they count against this repository's storage).

## Trigger it instantly when the upstream changes

The upstream repository cannot push to this one without a webhook. If you own
the upstream repository, add a webhook
(Settings -> Webhooks -> Add webhook):

- **Payload URL**: `https://api.github.com/repos/<owner>/spotyhi_track/dispatches`
- **Content type**: `application/json`
- **Secret**: a secret you also store here as `DISPATCH_TOKEN` (any string)
- **Events**: just the push event

A scheduled run every 24 hours needs no webhook at all.

## Permissions

The workflow uses the built-in `GITHUB_TOKEN` with `contents: write`. If your
repository settings restrict the default token, allow write access under
Settings -> Actions -> General -> Workflow permissions, or add a personal
access token as the `SYNC_TOKEN` secret (the workflow prefers it when set).

## Credit and license

Upstream: [BitChord](https://github.com/kushagrasinghx/BitChord) by Kushagra
Singh and contributors. Licensed under GPL-3.0 (see [`LICENSE`](LICENSE)).
