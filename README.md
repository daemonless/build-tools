# build-tools

Pinned FreeBSD build tools bundles for daemonless CI.

Each release publishes tarballs of FreeBSD `.pkg` files (with full dependency trees) for `amd64`, `aarch64`, and the incremental `amd64` screenshot add-on. Used by [daemonless/workflows](https://github.com/daemonless/workflows) and [daemonless/dbuild](https://github.com/daemonless/dbuild) to install CI tooling without depending on `pkg.FreeBSD.org` at build time.

## Usage

[daemonless/workflows](https://github.com/daemonless/workflows) automatically resolves the latest release. No configuration needed.

To pin a specific release, pass `build_tools_ref` to the reusable workflow:

```yaml
jobs:
  build:
    uses: daemonless/workflows/.github/workflows/daemonless-build.yaml@v1
    with:
      image_name: myapp
      build_tools_ref: freebsd-15.1-20261201
    secrets: inherit
```

## Releasing

Runs monthly on the 1st via schedule, or trigger manually via `workflow_dispatch`. The workflow retains the 3 most recent releases.

## Adding a new FreeBSD version

Update `FREEBSD_RELEASE` in `.github/workflows/build-tools.yaml` and trigger a build.

## License

BSD-2-Clause
