# My Sensus apps

SPAppstore repository for the Volvo Sensus head unit. Currently empty — ready for future packages.

> [!WARNING]
> **Disclaimer:** apps published here are reposted from third-party open-source
> projects, not written by me; local modifications were **created by AI**
> and are **not verified**. Use everything **entirely at your own risk** —
> installing unofficial software on a car head unit can damage it.
> See [DISCLAIMER.md](DISCLAIMER.md) for details.

## Add this repository

In SPAppstore, open **Repositories**, press **Add repository** and type this
repository's GitHub name, `user/repo`, or the web address of this folder.
`discoverable` is `false`, so it will not appear on the Discover page.

## Structure

```
spappstore.json        the index the Store downloads (committed here)
packages/              empty placeholder; zip/vbf packages are NOT committed
images/                empty placeholder; PNG icons are NOT committed
```

`.gitignore` blocks `packages/*` and `images/*` (except `.gitkeep`) and `upload/`,
so this repository stays small and its git history never contains binaries.

## Publishing an app

Packages live on **GitHub Releases** (one Release per package, so any single
package can be deleted later without touching git history). The `url` in
`spappstore.json` is the full `https://github.com/Fly046/repository/releases/download/<tag>/<file>.zip`
address; `size` and `sha256` are checked by the Store on install.

`repo-tool.py` is in the `tools` folder of SPAppstore; `docs/repositories.md` there explains it.

```sh
# First release of an app (repo-tool.py writes the zip to upload/ for you to attach to a Release)
python repo-tool.py add . path/to/app-folder --version 1.0.0 --summary "What it does" \
    --url https://github.com/Fly046/repository/releases/download/<tag>/<file>.zip

# Upgrade A -> A1: --forget drops A from versions and from the index, so the Store
# shows only A1 (installed A is offered the upgrade; A is not needed for that)
python repo-tool.py add . path/to/A1 --version 1.0.1 --forget \
    --url https://github.com/Fly046/repository/releases/download/<tag>/<file-A1>.zip

python repo-tool.py check .
python repo-tool.py test .          # installs every app with the real Store service, on a PC
git add spappstore.json && git commit -m "Release A1" && git push
```

To retire a package completely, remove its entry from `spappstore.json`, push,
and delete the corresponding Release (or just one asset from it). The Store
then no longer lists it, and its download URL returns 404.
