# Hyperspace offline pack

Every file a Hyperspace install would download, in one folder, for a machine that cannot reach the package registry.

You do not use this repo by itself. It goes inside a copy of [Hyperspace](https://github.com/sazonsupreme/hyperspace), and that repo's install uses it.

## Use it

From the root of your Hyperspace folder:

```sh
git clone --depth 1 https://github.com/sazonsupreme/hyperspace-helper.git offline
sh skills/install/scripts/preflight.sh
```

No git? This does the same:

```sh
mkdir offline && curl -fsSL https://github.com/sazonsupreme/hyperspace-helper/archive/refs/heads/main.tar.gz | tar -xz -C offline --strip-components=1
```

The preflight finds the pack, checks that it matches your copy of Hyperspace, and prints the commands to run. The install then downloads nothing. With a coding agent, say "install Hyperspace from the offline pack".

## What is in it

| Folder | What it holds |
| --- | --- |
| `npm/` | The package file for every entry in Hyperspace's lockfile, and the pinned pnpm, exactly as the public registry serves them |
| `node/` | The official Node.js build for each machine, with the checksums nodejs.org publishes |
| `MANIFEST.json` | Which lockfile, pnpm and Node.js the pack was built for, and which machines it covers |

It covers Macs (Apple silicon and Intel) and x64 Linux.

Files over 45 MB are stored in pieces (`.part-00`, `.part-01`, and so on) to stay inside GitHub's file size limit. The install joins them again.

## Why you can trust the files

Nothing here is modified, and nothing is taken on trust:

- The install checks every package file against the integrity value in Hyperspace's lockfile, the same check a download from the registry gets. A changed file is refused.
- Node.js is checked against the SHA-256 that nodejs.org publishes, before it is unpacked.

## Keeping it current

The pack matches one version of Hyperspace's lockfile. When Hyperspace's dependencies change, the pack has to be rebuilt, or the preflight will say the two do not match.

To rebuild it: open this repo's **Actions** tab, choose **Build the pack**, and press **Run workflow**. It runs Hyperspace's own builder (`scripts/offline-pack.mjs`) on a machine with open network access and commits what changed.

## Licences

The files in `npm/` and `node/` are third-party software, redistributed unmodified. Each package carries its own licence inside its file. Hyperspace only depends on permissively licensed packages, and checks that with `pnpm licences`.
