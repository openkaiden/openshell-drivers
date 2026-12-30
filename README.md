# openshell-drivers

Standalone builds of the [OpenShell](https://github.com/ai-openshell/openshell) compute drivers
(VM, Podman and Docker).

Since v0.1.13, OpenShell releases no longer include these binaries. Their source moved to
[ai-openshell/desktop](https://github.com/ai-openshell/desktop), which doesn't publish them. This
repository contains no driver code: it builds a given `ai-openshell/desktop` tag and publishes the
result in a release with the same tag.

## Build a tag

Run the [release workflow](https://github.com/openkaiden/openshell-drivers/actions/workflows/release.yaml)
with the `ai-openshell/desktop` tag, or use the GitHub CLI:

```sh
gh workflow run release.yaml -R openkaiden/openshell-drivers -f tag=v0.1.15
```

The run fails if the release already exists. To rebuild a tag, delete its release and Git tag first.

## Release assets

| Asset | Content |
|---|---|
| `openshell-driver-vm-<triple>.tar.gz` | VM driver |
| `openshell-driver-podman-<triple>.tar.gz` | Podman driver |
| `openshell-driver-docker-<triple>.tar.gz` | Docker driver |
| `openshell-supervisor-aarch64-apple-darwin.tar.gz` | Host supervisor for the VM driver; OpenShell releases only include it for Linux |
| `openshell-vm-kernel-<arch>.tar.gz` | Linux guest kernel for the VM driver (`vm-kernel`) |
| `SHA256SUMS` | Checksums |

`<triple>` is `aarch64-apple-darwin`, `x86_64-unknown-linux-gnu` or `aarch64-unknown-linux-gnu`.
`<arch>` is `x86_64` or `aarch64`; use `aarch64` on Apple silicon.

The macOS binaries are signed ad hoc, the VM driver with the Hypervisor entitlement.

## Use the drivers

Use the drivers with the OpenShell version given in the release notes: the gateway and the drivers
must be upgraded together.

Every driver needs the static Linux `openshell-sandbox` binary for the architecture of the sandboxes.
It is in the OpenShell release (`openshell-sandbox-<arch>-unknown-linux-musl.tar.gz`):

```toml
[openshell.drivers.podman]
sandbox_runtime_path = "/path/to/openshell-sandbox"
```

The VM driver also needs:

- the guest kernel from this release:

  ```toml
  [openshell.drivers.vm]
  kernel_path = "/path/to/vm-kernel"
  sandbox_runtime_path = "/path/to/openshell-sandbox"
  ```

- the `OPENSHELL_VM_SUPERVISOR_BIN` environment variable, set to the path of `openshell-supervisor`
  (on Linux, from the OpenShell release)

To use drivers that are not next to `openshell-gateway`, set `driver_dir` in `[openshell.gateway]`.

## License

Apache-2.0
