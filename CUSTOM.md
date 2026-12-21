# Streeters fork notes

This is a fork of [karlomikus/vue-salt-rim](https://github.com/karlomikus/vue-salt-rim).

**Tracks upstream:** v5.15.1, with no source changes.

## How Streeters runs Salt Rim now

- Production (`bar.streeter.cc`, Proxmox VM 100) runs the **upstream** image at the version matching
  Bar Assistant (salt-rim 5.15.1 with Bar Assistant 6.17.1). It does not use an image built from this fork.
- Branding comes from Bar Assistant data, not from code:
  - **Header logo** = the bar's image. Salt Rim 5 shows the first image of the active bar in the header
    (`SiteLogo.vue`, max 40 x 40 px). Bar 1 currently uses the white "The Streeters" wordmark (333 x 128 webp).
    `streeters/bar-logo.png` (square SD badge, 512 px) is an alternative that fills the square slot better.
    Change it in Salt Rim under **Bar settings > Edit bar > Images**, or by API: upload with `POST /api/images`,
    then `PUT /api/bars/{id}` with `images: [<image id>]`.
  - **Header title / subtitle** = the bar's name and subtitle ("Streeters Distillery").
- `streeters/wordmark-white-h128.png` is the wide wordmark, kept here for any future header patch.
- The full brand kit lives outside this repo (project files `brand/`).

## What changed in the v5 cleanup

The fork used to be v4.14.1 plus a dark-only palette, a custom `SiteHeader.vue`, custom
`public/bg.png`, `favicon.png` and `logo-black.png`, and a CI job that published
`ghcr.io/sticctape/vue-salt-rim:prod`. None of that applies to v5, which has its own dark theme, so the
tree was reset to upstream v5.15.1. The old state is commit `fc8d73ec` on `develop` history if anything
needs to be looked up.

Fork-only differences now:

| File | Why |
| --- | --- |
| `.github/workflows/build-dev-image.yml`, `build-image.yml` | Manual only (`workflow_dispatch`), GHCR only, no Docker Hub (the fork has no Docker Hub secrets). Upstream tags synced into the fork no longer publish images. |
| `.gitignore` | Ignores `.claude/settings.local.json`. |
| `streeters/` | Logo files used as Bar Assistant bar images. |
| `CUSTOM.md` | This file. |

## Syncing with upstream

1. `git remote add upstream https://github.com/karlomikus/vue-salt-rim.git` (once)
2. `git fetch upstream --tags`
3. `git checkout -b sync-vX.Y.Z develop` then `git merge vX.Y.Z`
4. Conflicts can only be in the files in the table above: keep the fork's version of those.
5. Match the Salt Rim version to the Bar Assistant version upstream pairs it with (see the
   Bar Assistant release notes) and update the image tag in the VM's compose file, not this repo.

## If Streeters ever needs a code patch

Keep it small and in its own commit, add the file to the table above, and run **Build unstable docker
image** by hand. Then point the VM's compose file at `ghcr.io/sticctape/salt-rim:dev` instead of the
upstream image.
