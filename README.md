# c3-deepwiki-symlink-test
Harmless test repository for HackerOne research (Cognition VDP, researcher joaocn2).
Contains symlinks pointing to non-sensitive system files (/etc/hostname, /proc/version) to check
whether indexers follow symlinks outside the repository. Nothing here is malicious.

- `docs/hostname.md` -> /etc/hostname
- `docs/kernel.md` -> /proc/version
- `docs/outside.md` -> ../../../../../../etc/hostname
