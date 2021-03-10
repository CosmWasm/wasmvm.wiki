## Update CosmWasm

1. Set version of `cosmwasm-std`/`cosmwasm-vm` in `Cargo.toml`
1. Run `cargo test` to update `Cargo.lock`
1. Run `make build-rust && make test` to test the changes

## Create a release

1. Merge all your work in main
1. Wait for the re-build of the libraries by the CI. This adds a _[skip ci] Built release libraries_ commit.
1. Pull latest main branch
1. `git tag v<version>`, review everything and `git push --tags`

Now the shared libraries are checked in at the new tag. A CI build is triggered by the tag, that creates [a release](https://github.com/CosmWasm/wasmvm/releases) including the static library build.