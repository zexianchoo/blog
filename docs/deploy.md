# Deploy blog.seanchoo.dev

Cloudflare Tunnel forwards the blog hostname to Nginx, which serves a static Hugo build. The GitHub merge updates the source. Publication requires a separate webroot update on the origin.

## Build the reviewed commit

Use a clean checkout of the approved merge commit from `origin/main`. Use Hugo 0.173.2 or later (the extended build is not needed). Log the exact Hugo version on each release. Build outside the repository’s tracked `public/` and `resources/` directories.

```bash
set -euo pipefail
git fetch origin main
git merge-base --is-ancestor "$RELEASE_COMMIT" origin/main
release="$(git rev-parse --short=7 "$RELEASE_COMMIT")"
build_root="$(mktemp -d)"
git worktree add --detach "$build_root/source" "$RELEASE_COMMIT"
hugo version
env HUGO_RESOURCEDIR="$build_root/resources" \
  hugo --source "$build_root/source" --environment production \
  --destination "$build_root/site"
```

Preview the build at desktop and narrow widths. Check the changed pages, images, canonical URLs, and the generated entries visitors use to find them.

## Package the changed output

Create a reviewed file list named `release-files.txt`, with one path per line relative to `$build_root/site`. Include the changed article HTML and assets, referenced generated styles and images, and any affected index pages, feeds, tags, search JSON, and sitemap.

Use the previous release build or a copy of the served site for comparison. The Hermes release used an overlay because the live webroot contained pages and files absent from the origin’s old, modified source checkout. The overlay leaves unlisted files intact. Treat intentional route removals as an explicit release change.

```bash
archive="$build_root/blog-$release.tgz"
COPYFILE_DISABLE=1 tar -C "$build_root/site" -czf "$archive" -T "$build_root/release-files.txt"
shasum -a 256 "$archive"
```

List the archive with `tar -tzf "$archive"` and confirm it contains exactly the reviewed relative paths and regular files.

## Stage the release on the origin

Find the current service target for `blog.seanchoo.dev` in the authenticated Cloudflare Tunnel dashboard. Match it to the Hugo origin in the private Proxmox inventory. Use the established SSH route through the Proxmox entry node to the node that owns the blog container, then run `pct exec "$BLOG_CT_ID" -- bash` on that node. Verify the Nginx virtual host and its configured root with `nginx -T`.

Transfer the archive over that same SSH route. The successful Hermes release streamed it to `pct exec "$BLOG_CT_ID" -- tee "$BLOG_ARCHIVE"`. Use a unique archive path on the origin and make the file readable by the webroot owner. The origin serves the build directly and the deploy does not require Hugo on that machine.

On the origin, set `BLOG_WEBROOT` to the root from Nginx, `BLOG_ARCHIVE` to the uploaded archive, `RELEASE_SHA256` to the recorded checksum, and `RELEASE` to the release short SHA. These commands run in Bash on the Linux origin.

```bash
set -euo pipefail
current="$BLOG_WEBROOT"
parent="$(dirname "$current")"
candidate="$parent/.candidate-$RELEASE"
rollback="$parent/.rollback-$RELEASE"

printf '%s  %s\n' "$RELEASE_SHA256" "$BLOG_ARCHIVE" | sha256sum --check
test -d "$current"
test ! -L "$current"
test ! -e "$candidate"
test ! -L "$candidate"
test ! -e "$rollback"
test ! -L "$rollback"
owner="$(stat -c %U "$current")"

python3 - "$BLOG_ARCHIVE" <<'PY'
from pathlib import PurePosixPath
import sys
import tarfile

with tarfile.open(sys.argv[1]) as archive:
    members = archive.getmembers()
    names = {member.name for member in members}
    assert members and len(names) == len(members)
    for member in members:
        path = PurePosixPath(member.name)
        assert member.isfile() and not path.is_absolute() and ".." not in path.parts, member.name
PY

cp -a --reflink=auto "$current" "$candidate"
runuser -u "$owner" -- tar -xzf "$BLOG_ARCHIVE" --unlink-first -C "$candidate"

python3 - "$candidate" "$BLOG_ARCHIVE" <<'PY'
from pathlib import Path
import sys
import tarfile

candidate = Path(sys.argv[1])
with tarfile.open(sys.argv[2]) as archive:
    for member in archive.getmembers():
        assert (candidate / member.name).read_bytes() == archive.extractfile(member).read(), member.name
PY
```

Compare several unchanged pages in `$current` and `$candidate` with `cmp`. Verify the changed article URLs appear in the expected staged indexes and feeds.

## Swap and verify

The candidate, live webroot, and rollback directory belong on the same filesystem. Define the exchange function in the origin shell. It uses Linux `renameat2` to swap both directories atomically.

```bash
exchange() {
  python3 - "$1" "$2" <<'PY'
import ctypes
import os
import sys

libc = ctypes.CDLL(None, use_errno=True)
renameat2 = libc.renameat2
renameat2.argtypes = [ctypes.c_int, ctypes.c_char_p, ctypes.c_int, ctypes.c_char_p, ctypes.c_uint]
if renameat2(-100, os.fsencode(sys.argv[1]), -100, os.fsencode(sys.argv[2]), 2) != 0:
    err = ctypes.get_errno()
    raise OSError(err, os.strerror(err))
PY
}
```

Set the Bash array `verify_files` to the release’s representative HTTP paths. Include at least the changed articles, their assets, the posts listing and feed, and the sitemap. Use file paths such as `posts/hermes/index.html` so the response bytes can be compared against disk.

```bash
test "${#verify_files[@]}" -gt 0
exchange "$current" "$candidate"

for file in "${verify_files[@]}"; do
  if ! curl -fsS --max-time 10 -H 'Host: blog.seanchoo.dev' \
    "http://127.0.0.1/$file" | cmp "$current/$file" -; then
    exchange "$current" "$candidate"
    printf '%s\n' 'Origin check failed. Restored the previous webroot.' >&2
    exit 1
  fi
done

mv -- "$candidate" "$rollback"
```

Check the canonical public URLs over HTTPS and follow the links from [the posts index](https://blog.seanchoo.dev/posts/). Verify the changed media, relevant feeds and search entries, and confirm the public copies match the reviewed build. Keep the previous webroot for rollback and record its path, source commit, checksum, and verified URLs. Remove the uploaded archive once the rollout is verified.

## Roll back

Confirm the recorded rollback directory belongs to the release currently served. Use `exchange "$current" "$rollback"` to restore the previous webroot, then verify the former public pages and discovery files through both the origin and public HTTPS. After the swap, the rollback directory holds the displaced release.

For reference, the [Hermes article](https://github.com/zexianchoo/blog/pull/3) and [TodoChoo and AOC Media refresh](https://github.com/zexianchoo/blog/pull/4) were deployed together from `c4d1b0d` using this path.

## Theme and local overrides

`themes/PaperMod` is an unmodified copy of upstream [PaperMod](https://github.com/adityatelange/hugo-PaperMod) at `2ede2cd` (2026-12-20). Do not edit it. Site customizations live in `layouts/` and `assets/`, which Hugo prefers over the theme: `layouts/home.html`, `layouts/_partials/{footer,svg}.html` and `assets/css/common/{post-entry,profile_posts}.css`. When updating the theme, compare those overrides with their upstream counterparts.
