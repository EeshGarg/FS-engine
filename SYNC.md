# Refreshing this mirror

This repo mirrors FitShield's `FS Engine/` directory. To refresh:

1. In a FitShield checkout, check out the release tag/commit to mirror.
2. Copy `FS Engine/*.js` and `FS Engine/package.json` over this repo's files (no renames; do not copy a LICENSE).
3. Refresh `README.md` from `FS Engine/README.md`, keeping the mirror banner (update version + commit hash) and absolute GitHub links.
4. Verify: `node -e` load `index.js` from here and from `FS Engine/`, run `loadBlocklists({ dataDir: "<FitShield>/data" })` on both, and compare `isBlockedHost` results over a sample of hosts. `package.json` version must equal FitShield's root version.
5. Commit on a branch and open a PR.
