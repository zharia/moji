# Nix development

Moji provides an optional Nix flake for a declarative system-tooling environment.
Nix supplies the host tools and native libraries; **Pixi remains authoritative
for Mojo, Rattler Build, and the project-level Conda environment**. The two
systems deliberately have separate responsibilities.

## Supported systems

- Linux x86-64 (x86_64-linux)
- Linux ARM64 (aarch64-linux)
- macOS ARM64 (aarch64-darwin)

These match the project's supported Pixi platforms. Other Nix systems are not
currently declared by the flake.

## Enter the development environment

Install Nix with flake support, then from the repository root:

```sh
nix develop
pixi install --locked
pixi run --locked check
```

To run the example:

```sh
pixi run --locked example
```

The flake does not install or replace the Mojo compiler itself. Pixi resolves
the exact Mojo version and all Conda dependencies from pixi.toml and the
committed pixi.lock. This avoids maintaining a second, potentially divergent
Mojo toolchain definition in Nix.

## Formatting

The flake exposes nix fmt through nixfmt-tree:

```sh
nix fmt
nix fmt -- --fail-on-change --no-cache
```

The second command verifies formatting without rewriting files. Mojo source
formatting remains governed by the Pixi tasks:

```sh
pixi run --locked format
pixi run --locked format-check
```

## Reproducibility and updates

The flake uses a Nixpkgs input on the nixos-26.11 release branch. The
**Lock Nix flake** GitHub Actions workflow creates and commits `flake.lock`
when the flake definition or lock workflow is first introduced. The lockfile
must be committed before the Nix validation job can pass.

For a local bootstrap, or when updating the input deliberately:

```sh
nix flake lock
git add flake.lock
git commit -m "chore(nix): lock development environment"
```

Review the resulting lockfile diff before committing it. To update the
Nixpkgs input deliberately, use:

```sh
nix flake update nixpkgs
```

The committed `flake.lock` pins the exact Nixpkgs revision used by the host
shell. The committed `pixi.lock` independently pins the Mojo and Conda
environment. Updating one lockfile does not update the other.

## Scope

This flake is a development environment, not yet a Nix package derivation.
Mojo packages are compiler-version-specific and are currently distributed
through the project's Conda package channel. A Nix derivation should only be
added once the Mojo compiler distribution/runtime closure and package
installation model can be represented and tested without bypassing Pixi's
compiler compatibility guarantees.
