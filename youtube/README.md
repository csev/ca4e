# CA4E YouTube playlist data

Course-specific YouTube metadata for CA4E. Shared tooling and the full workflow
live in [`media-util`](../../media-util/README.md)
(`/Users/csev/htdocs/media-util`).

Lecture binaries, `media.yaml`, and captions live in
`~/Desktop/teach/ca4e-media` (`MEDIA_ROOT` / `MEDIA_YAML` / `WHISPER_ROOT` /
`CAPTIONS_ROOT` in `media.env`). Layout for that tree is in its `README.md`.
Retired masters go in `~/Desktop/teach/ca4e-media-archive`.

## Files here

- `youtube-playlist.jsonl` — playlist dump used when building `media.yaml`
- `youtube-oauth-token.json` — cached OAuth token after first consent

OAuth client secret (Desktop app JSON) lives outside the course tree:

```text
~/.ssh/youtube_client_secret.json
```

(or set `YOUTUBE_CLIENT_SECRETS`). Smoke-test with `test-youtube-oauth.py`.

Course env (repo root): `../media.env`

## Workflow (summary)

```bash
source /Users/csev/htdocs/ca4e/media.env
cd /Users/csev/htdocs/ca4e

# 1. Download existing YouTube playlist
dump-youtube-playlist.sh

# 2. Align lessons.json <-> MEDIA_ROOT
compare-lessons-root.py

# 3. Refresh disk metadata in media.yaml
update-media-meta-from-fs.py
# update-media-meta-from-fs.py --apply

# 4. Sync titles into lessons.json
update-lessons-from-media-yaml.py --dry-run
# update-lessons-from-media-yaml.py

# 5. Push titles / descriptions / tags to YouTube (optional; OAuth required)
test-youtube-oauth.py                # once, if needed
update-youtube-from-media-yaml.py    # dry-run
# update-youtube-from-media-yaml.py --apply
```

Captions and title drafts are made in the media folder:

```bash
source /Users/csev/Desktop/teach/ca4e-media/media.env
cd /Users/csev/Desktop/teach/ca4e-media
tv captions --apply
tv describe --apply
```

See the media-util [INSTALL.md](../../media-util/INSTALL.md) and
[README.md](../../media-util/README.md) for install notes and the full workflow.
