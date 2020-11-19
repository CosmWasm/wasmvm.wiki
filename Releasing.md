1. Set version of `cosmwasm-std`/`cosmwasm-vm` in `Cargo.toml`
1. Update `version` field in `Cargo.toml`
1. Run `cargo test` to update `Cargo.lock`
1. Create PR branch, commit, push and merge PR into master
1. Wait for the re-build of the libraries by [circle-bot](https://github.com/CosmWasm/wasmvm/commits?author=circle-bot)
1. Pull latest master
1. `git tag v<version>`, review everything and `git push --tags`