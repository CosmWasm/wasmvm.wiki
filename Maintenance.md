This page contains instructions for maintainer, not users.

## Update CosmWasm

1. Set version of `cosmwasm-std`/`cosmwasm-vm` in `libwasmvm/Cargo.toml`
1. Run `(cd libwasmvm && cargo check)` to update `libwasmvm/Cargo.lock`
1. Update testing contracts: `(cd testdata && ./download_releases.sh v0.13.0)`
1. Run Rust tests: `(cd libwasmvm && cargo test)`
1. Run Go tests: `make build-rust && make test` (This will create `libwasmvm.*` files. Don't commit those)

## Create a release

1. Merge all your work in main
1. `export NEW_WASMVM_VERSION="1.2.1"`
1. If you do a major version bump: Go requires you to change the package suffix to `v2` / `v3` / ... and update all imports to that
1. Update version in `Cargo.toml`, update lockfile and commit to main:
   ```
   gsed -i -e "s/^version[[:space:]]*=[[:space:]]*.*$/version = \"$NEW_WASMVM_VERSION\"/" libwasmvm/Cargo.toml
   (cd libwasmvm && cargo check)
   git add libwasmvm/Cargo.* && git commit -m "Set libwasmvm version to $NEW_WASMVM_VERSION"
   git push
   ```
1. Wait for the re-build of the shared libraries by the CI job [deploy_to_git](https://github.com/CosmWasm/wasmvm/blob/v0.14.0-beta1/.circleci/config.yml#L112-L144). This adds a _[skip ci] Built release libraries_ commit. Pull latest main branch.
   ```
   watch --interval 20 'git pull && git log'
   ```
1. `git tag "v$NEW_WASMVM_VERSION"`, review everything and `git push --tags`

Now the shared libraries are checked in at the new tag. A CI build is triggered by the tag, that creates [a release](https://github.com/CosmWasm/wasmvm/releases) including the static library build. Once the release is done, add some meaningful description to the release, as it is shown to people using dependabot. Especially consensus-breaking changes are of interest here.

### Release builders

1. Bump version in `builders/Makefile`
   ```diff
   -BUILDERS_PREFIX := cosmwasm/libwasmvm-builder:0100
   +BUILDERS_PREFIX := cosmwasm/libwasmvm-builder:0101
   ```
   and `Makefile`
   ```diff
   -BUILDERS_PREFIX := cosmwasm/libwasmvm-builder:0100
   +BUILDERS_PREFIX := cosmwasm/libwasmvm-builder:0101
   ```
2. Finalize README section:

   ```diff
   diff --git a/builders/README.md b/builders/README.md
   index f262d5a..6dd0a57 100644
   --- a/builders/README.md
   +++ b/builders/README.md
   @@ -23,6 +23,8 @@ See those DockerHub repos for all available versions of the builder images.
    
    **Unreleased**
    
   +**Version 0101:**
   +
    - Update Rust to 1.81.0.
    - Update Dockerfile.cross from Debian Bullseye to Bookworm ([#533])
    - Rename `.cargo/config` to `.cargo/config.toml` to silence warning
   ```
3. Update `docs/COMPILER_VERSIONS.md`
4. Create PR branch and commit
5. Build images: `(cd builders && make docker-images)`
6. Check and publish
7. Push PR branch to use the new images