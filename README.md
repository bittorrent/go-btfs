# BTFS — BitTorrent File System

![BTFS decentralized file storage network](assets/btfs-4.1.1-banner.webp)

BTFS is a peer-to-peer file storage and sharing system built on the BitTorrent ecosystem. It uses distributed networking and content addressing to let nodes store and retrieve data across the network.

- **Repository:** [brijazg/go-btfs](https://github.com/brijazg/go-btfs)
- **Documentation:** [BTFS documentation](https://docs.btfs.io/)
- **Community:** [BTFS Discord](https://discord.com/invite/tJ4fz6C6rw)
- **License:** [MIT](LICENSE)

## Version status

The source currently identifies itself as **4.1.0**. The **4.1.1 maintenance cycle is in review**; it must not be treated as a stable release until the required build, test, compatibility, and security checks pass and a tagged release is published.

See [BTFS 4.1.1 maintenance review](BTFS-4.1.1-REVIEW.md), the [4.1.1 tester guide](TESTING-4.1.1-RC1.md), and the [draft release notes](RELEASE_NOTES_4.1.1.md) for scope and acceptance criteria.

## Install BTFS

For supported pre-built packages and platform-specific instructions, use the official [installation guide](https://docs.btfs.io/docs/install-run-btfs20-node). Pre-built releases for this repository are listed on the [GitHub Releases page](https://github.com/brijazg/go-btfs/releases).

### System requirements

- Linux, macOS, or Windows for supported pre-built packages.
- Building from source requires a Go toolchain matching the version declared in [go.mod](go.mod) (currently Go 1.23), GNU Make, and Git.
- A C compiler may be required for build configurations that enable native dependencies.
- Resource use depends on node configuration, workload, and network conditions. Leave sufficient disk space for the repository and stored content.

### Initialize a node

Use a dedicated test repository when evaluating a candidate build. Do not use production identity material or valuable data for first-run testing.

```sh
btfs init
```

Initialize for the BTTC test network when that is the network you intend to use:

```sh
btfs init -p storage-host-testnet
```

Start the daemon with the chain ID required by your selected network. For BTTC testnet:

```sh
btfs daemon --chain-id 1029
```

The daemon prints its API and gateway listener addresses when it starts. Keep administrative APIs bound to trusted local interfaces; do not expose the API port directly to the public internet. Follow the official documentation before changing network, API, or gateway settings.

## Build from source

Clone this repository and build with the repository's Makefile:

```sh
git clone https://github.com/brijazg/go-btfs.git
cd go-btfs
go version
go mod download
make build
```

To install the binary using the project's install target:

```sh
make install
```

The project Makefile also provides test and maintenance targets. See [Rules.mk](Rules.mk) for the available targets and [TESTING-4.1.1-RC1.md](TESTING-4.1.1-RC1.md) for the candidate validation checklist.

## Docker

Build the image from the repository root:

```sh
docker build -t btfs:local .
```

Review the Dockerfile and official documentation before running a node. Persist the repository directory, protect node identity and credentials, and publish only the ports required by your deployment. Do not publish the administrative API to an untrusted network.

## Basic usage

Create a small test file, add it to BTFS, and retrieve it by the returned content reference:

```sh
printf 'hello BTFS\n' > hello.txt
btfs add hello.txt
# Use the CID printed by the add command:
btfs cat <CID>
```

Common commands include:

| Command | Purpose |
| --- | --- |
| `btfs init` | Initialize a local repository |
| `btfs daemon` | Start the BTFS daemon |
| `btfs add <path>` | Add file or directory content |
| `btfs cat <CID>` | Read content by reference |
| `btfs get <CID>` | Retrieve content |
| `btfs pin` | Manage pinned content |
| `btfs config` | Inspect or update node configuration |
| `btfs version` | Print version information |

Use `btfs <command> --help` for the exact options supported by the binary you have installed.

## Development and validation

Before proposing a release, run the checks relevant to your environment:

```sh
go mod verify
go test ./...
go vet ./...
go build ./...
```

For BTFS 4.1.1 candidate testing, also verify fresh initialization, daemon start/stop/restart, file add/retrieval integrity, pinning, gateway/API behavior, repository persistence, and upgrade/rollback behavior using a disposable copy of a BTFS 4.1.0 repository.

Report reproducible issues through [GitHub Issues](https://github.com/brijazg/go-btfs/issues). Include OS, architecture, Go version, commit, exact reproduction steps, expected and actual results, and sanitized logs. **Never post seed phrases, private keys, keystore files, access tokens, passwords, or unredacted configuration.**

## Project structure

- `cmd/btfs/` — command-line application
- `core/` — core BTFS functionality
- `plugin/` — plugin integration
- `test/` — test support and suites
- `Rules.mk` — build and test targets
- `.github/workflows/` — CI and security workflows

## License

BTFS is distributed under the [MIT License](LICENSE).
