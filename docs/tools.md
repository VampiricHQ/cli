# Ship a standalone Blood tool

A tool is a native executable installed for one Blood project. Packaging
uses the project's compiler. Running the installed tool needs neither the
compiler nor a global installation of the tool.

## Build and share a bundle

From a plain Blood executable package with an `entry`, an exact
`major.minor.patch` version, a pinned Blood compiler and a frozen
`package.lock`, run the following commands.

```sh
vamp tool package --commands check,report
vamp tool package --target linux-x64 --commands check,report --json
```

Vamp builds a release with a generic CPU profile. It inspects the ELF
header, GNU loader, shared libraries, glibc requirements and search paths
with `llvm-readobj` and `llvm-readelf`. Install those on the build host.
The default target is the host. Linux x64 and Linux arm64 are supported
when the selected Blood toolchain has the matching linker and runtime.
A cross-build verifies the artifact without running it. Exercise it on
the target before distribution.

For example, a Linux x64 maintainer with a configured AArch64 Clang
toolchain can run the following from the tool project. Set `ARM_CC` to
the cross-compiler, `ARM_SYSROOT` to the directory containing the target's
`lib/ld-linux-aarch64.so.1`, and `BUNDLE` to the reported directory.

```sh
BLOOD_CC="$ARM_CC" vamp tool package --target linux-arm64 --commands check,report
qemu-aarch64-static -L "$ARM_SYSROOT" "$BUNDLE/bin/olive" check
```

With Blood 0.0.24, a Linux x64 run verified the native build and an
arm64 build ran under QEMU with the matching GNU libraries. Installing
that arm64 bundle on x64 failed before writing a pin. The runtime report
records only the artifact inspection. QEMU is a separate check.

Share the entire directory under
`tmp/tools/NAME/VERSION/TARGET/DIGEST/`. The JSON report gives its path
as `data.standalone.directory`, relative to the executable package, and
its SHA-256 as `data.standalone.sha256`. The digest covers the exact
`tool.json` bytes. That manifest includes the Blood version, lock digest,
target, runtime requirements and SHA-256 and size of every installed file.
Deliver the digest through a trusted channel. Anyone able to change both
the bundle and the expected digest could supply a different program.

The bundle contains `bin/NAME`, `tool.json` and Bash, fish and Zsh files in
`completions/`. Supply simple comma-separated subcommand names with
`--commands` to offer them alongside `--help` and `--version`. Vamp does
not edit shell startup files. To enable completions for a direct invocation
of `olive`, put the verified `bin` directory on your shell's path and source
`completions/olive.bash` or `completions/olive.fish`. For Zsh, add the
directory containing `_olive` to `fpath` before initializing completions.

## Install and run in a project

Run these commands from a consumer project. Replace the paths and
digests with those from the publisher.

```sh
vamp tool install ../olive-1.0.0 --sha256 "$OLIVE_SHA256"
vamp tool info olive
vamp tool run olive -- check "two words"
vamp tool run olive --json -- report --json
```

Install checks the bundle, host architecture, loader and glibc version
before switching pins. Linux consumers need `/usr/bin/getconf` and the
libraries shown by the package report. Project-local files live under
`.vamp/tools/DIGEST/` at the workspace root. Keep `.vamp/tools/` out of
version control and commit the generated `vamp.tools.json` at that root.
A workspace shares one pin per name. The names `vamp` and `blood` are
reserved. These commands leave the Vamp launcher and Blood lock alone.

Only run trusted tools. They inherit the calling directory, environment
and, in terminal mode, the standard streams. A local installation provides
no sandbox. Vamp verifies the pin and files again before execution and
returns the child's exit code. With `--json`, inspect `data.child_status`,
`data.run.stdout` and `data.run.stderr`. Omit `--json` for interactive input
or output beyond the 4 MiB capture limit. Flags after `--` belong to the tool.

## Restore in CI

Check out the committed pins and retrieve the bundle directory from your
artifact store. Only an exact match for an existing pin can be installed
without a separate digest.

```sh
vamp tool install ./artifacts/olive
vamp tool run olive -- check
```

## Update or recover

```sh
vamp tool update olive ../olive-1.1.0 --sha256 "$NEW_OLIVE_SHA256"
vamp tool info olive --json
vamp tool rollback olive
```

Update requires the same name and target and a newer numeric version.
Reapplying the current digest keeps the previous pin. Rollback verifies
the previous local bundle and restores its exact pin, even if the current
executable was damaged. The previous bundle must still be present locally.
On a fresh runner, restore the earlier committed pins and corresponding
artifact instead. A failed verification leaves the active pin unchanged.

The [executable test](../dev/framework/test/standalone_tool_smoke_tests.blood)
builds two releases, restores a clean CI project, checks output and exit
codes and exercises tamper detection and recovery.
