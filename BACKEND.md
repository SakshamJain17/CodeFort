# Copeybara backend and runtime workspace

This repository contains the complete existing Copeybara implementation for the CodeSolstice project. It preserves the original MIT license and attribution. Source snapshot: Harman206/HACKETH-MUMBAI at `95669a3a13875666c2c97c047285b0251475dea0`; this import does not represent newly written hackathon code.

Copeybara has no central application backend on the user's exit path. Its server-side components are a Node watcher, protocol integration tooling, Solidity setup/permission contracts, and a local demonstration harness. The kit and extension use shared TypeScript packages directly. The full workspace is included so those internal dependencies are present.

## Set up a fresh checkout

Use Node.js 22 and pnpm 9.15.9. Foundry is additionally required for contract tests and mainnet/Sepolia fork tests.

```sh
git clone --recurse-submodules https://github.com/SakshamJain17/CodeSolstice.git
cd CodeSolstice
corepack enable
corepack prepare pnpm@9.15.9 --activate
pnpm install --frozen-lockfile
pnpm typecheck
pnpm test
```

If another pnpm installation appears first on PATH, correct that before running tests: build tests spawn `pnpm` as a child process. `node --version` should be v22 and `pnpm --version` should be 9.15.9.

## Build the client artifacts used by the harness

```sh
SOURCE_DATE_EPOCH=0 pnpm --filter @copeybara/kit build
node apps/extension/scripts/build.mjs
pnpm --filter @copeybara/site build
```

## Run the local demo services

```sh
pnpm --filter @copeybara/harness start
```

The demo portal runs at http://localhost:8090 and the built kit at http://localhost:8000. The mock protocol, hijacked-page fixture and RPC proxy run on additional local ports printed on startup. Attack Theater is disabled until separately configured with testnet deployments and dedicated test-wallet keys. Without these keys, local portal and kit serving still run; this is not a completed on-chain attack/rescue session.

The harness contains deliberately malicious test fixtures. Run it only in your authorized test environment and keep it off the public internet.

## Run the watcher

```sh
cp apps/watcher/.env.example apps/watcher/.env
# Edit the ignored file with your own dedicated Sepolia watcher key and configuration.
set -a
. apps/watcher/.env
set +a
pnpm --filter @copeybara/watcher start
```

The watcher key must have only the status/blocklist setter roles for the watched ENS name. Changing the name does not grant those roles. Follow docs/protocol-integration.md and the deployment scripts to provision your own setup. Use a test wallet funded for Sepolia transactions. Never reuse mainnet keys.

Optional status endpoints, enabled by STATUS_PORT, are `GET /status` and `GET /healthz`; STATUS_HOST defaults to 127.0.0.1. A healthy HTTP server alone does not establish that ENS configuration, signing permissions and network connectivity work. ANTHROPIC_API_KEY is optional and only enables incident-note generation; deterministic monitoring does not require it.

## Protocol tooling and contracts

```sh
pnpm copeybara --help
# With Foundry installed and appropriate RPC environment variables:
cd contracts
forge test
# From repository root:
pnpm test:fork
```

Live ENS writes, deployment and fork tests require external RPCs, testnet gas and provisioned accounts. This repository does not include private keys or transfer control of the original demo ENS name or deployed contracts.

## Source map

| Path | Role |
| --- | --- |
| apps/watcher | Site monitoring, bounded ENS incident writes, status/health endpoints |
| packages/protocol-cli | Manifest, release, verification, incident and drill tooling |
| packages/core, guard, quorum, ens, sitecheck | Shared codecs, transaction policy, chain reads, ENS and fingerprints |
| packages/adapters, exec | Position discovery, withdrawal construction and execution checks |
| contracts | Solidity deployments, role setup and contract tests |
| harness | Isolated test services and controlled demonstration fixtures |
| replay | Historical incident replay lab |
| apps/kit, extension, site | Client applications and demo/download interface |

See README.md for the full product description, docs/threat-model.md for security boundaries and docs/benchmarks for recorded evaluation. Recorded results are not an independent audit or a guarantee of mainnet safety.
