# Upstream maintenance

Master is the only long-lived branch and tracks stable Zig and the stable
Turso SDK Kit. Keep both inputs pinned. Ignore nightlies and prereleases.

Check the official releases, then prepare the smallest compatible change in an
isolated checkout. Verify immutable tag and archive provenance, audit ABI and
ownership changes, and run the relevant native and package tests before
pushing to master. Check hosted CI for the pushed commit and investigate any
failure before considering it supported.

Do not force-push or create a release or tag as part of routine maintenance.
