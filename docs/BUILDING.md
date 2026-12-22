# Building and testing PEP-DEX

PEP-DEX is upstream [Satchel](https://github.com/PoC-Consortium/satchel) built with
the brand `pepdex`. The swap engine, the coin definitions, the relays and the
interface are upstream's. The differences are:

| Where | What |
|---|---|
| `brands/pepdex/` | name, identifier, ports, colours, logo, icons, wording, shown coins |
| `.github/workflows/release.yml` | the default brand is `pepdex` |
| `.github/workflows/ci.yml` | additionally builds and tests the `pepdex` brand |
| `.github/workflows/pep-probe.yml` | checks the public Electrum servers |
| `satchel/src/main.rs`, `adopt_pep_dex_config` | takes over the settings of PEP-DEX versions before 1.1 (`pep-dex.json`) |
| `README.md`, `docs/BUILDING.md`, `docs/RELEASE-CHECKLIST.md`, `docs/PEP-PLAN.md` | documentation |

Do not change the `identifier` or the `ports` in `brands/pepdex/brand.json`: the
identifier is the name of the data folder that holds the users' wallets.

## Building

Prerequisites are upstream's, see [wiki/Building-from-Source.md](wiki/Building-from-Source.md).

```sh
export SATCHEL_BRAND=pepdex
cargo build --release --manifest-path pact/Cargo.toml -p pactd -p pact-cli
mkdir -p satchel/binaries
cp pact/target/release/pactd    satchel/binaries/pactd-<target-triple>
cp pact/target/release/pact-cli satchel/binaries/pact-cli-<target-triple>
(cd satchel/ui && npm ci)
node brands/tauri-config.mjs pepdex
cd satchel && cargo tauri build --config tauri.brand.conf.json
```

## Test installers without a release

*Actions → Release Satchel → Run workflow*, choose the branch, leave the brand
empty. The installers are attached to the run. Only a version tag creates a
(draft) release.

## Taking over a new Satchel version

```sh
git remote add upstream https://github.com/PoC-Consortium/satchel
git fetch upstream --tags
git merge v<version>
```

Conflicts can only appear in the files listed above. If upstream removed a text
that `brands/pepdex/wording/` rewords, the interface build stops and names the key.
