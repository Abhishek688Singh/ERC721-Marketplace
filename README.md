# ERC721 Marketplace & NFT Collection

A Foundry-based Ethereum smart-contract repository implementing two ERC-721 NFT architectures — an off-chain IPFS-backed collection (`BasicNft`) and a 100% on-chain, state-mutable Base64 SVG collection (`MoodNft`) — complete with deterministic deployment scripts, `foundry-devops` interaction scripts, unit/integration test suites, GitHub Actions CI, and verified Sepolia testnet broadcasts.

> **Repository Scope Note:** Currently, `src/` implements the two ERC-721 collection contracts (`BasicNFT.sol` and `MoodNft.sol`) and their deployment/interaction tooling; marketplace listing/escrow/order-book contracts are not yet implemented in `src/`.

---

## Table of Contents

1. [Architecture Overview](#architecture-overview)
2. [Smart Contracts Reference](#smart-contracts-reference)
3. [Repository Structure](#repository-structure)
4. [Prerequisites & Installation](#prerequisites--installation)
5. [Configuration & Environment Variables](#configuration--environment-variables)
6. [Usage (Build, Test, Coverage, Gas)](#usage-build-test-coverage-gas)
7. [Deployment & On-Chain Interactions](#deployment--on-chain-interactions)
8. [Verified Test, Coverage & Gas Metrics](#verified-test-coverage--gas-metrics)
9. [Sepolia Deployment Record](#sepolia-deployment-record)
10. [Security & Design Notes](#security--design-notes)
11. [License](#license)

---

## Architecture Overview

The repository contrasts two distinct NFT metadata patterns built on OpenZeppelin's `ERC721` (`pragma solidity ^0.8.19`, compiled with `Solc 0.8.35`):

```mermaid
flowchart LR
    U["User / Script"] -->|"mintNft(tokenUri)"| B["BasicNft (DOG)<br/>src/BasicNFT.sol"]
    B -->|"s_tokenIdToUri[id]"| IPFS["Off-Chain IPFS Metadata<br/>metadata/lawn.json"]

    D["DeployMoodNft.s.sol"] -->|"vm.readFile(./images/*.svg)<br/>svgtoImgUri()"| M["MoodNft (MN)<br/>src/MoodNft.sol"]
    U -->|"mintNft()"| M
    U -->|"flipMood(tokenId)"| M
    M -->|"tokenURI(id)"| B64["On-Chain Base64 JSON + SVG<br/>data:application/json;base64,..."]
```

| Contract | File | Name / Symbol | Metadata Storage | Dynamic State | Access Control |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `BasicNft` | `src/BasicNFT.sol` | `"Doggi"` / `"DOG"` | Off-chain URI (`ipfs://...`) | Static per `tokenId` | Permissionless `mintNft` |
| `MoodNft` | `src/MoodNft.sol` | `"Mood Nft"` / `"MN"` | 100% on-chain Base64 JSON + SVG | `mood` enum (`HAPPY` ↔ `SAD`) | Owner or approved operator on `flipMood` |

---

## Smart Contracts Reference

### 1. `BasicNft` (`src/BasicNFT.sol`)

Minimal ERC-721 collection storing a caller-supplied metadata URI per minted token ID.

* **State Variables**
  * `uint256 private s_tokenCounter`: Auto-incrementing token ID counter initialized to `0`.
  * `mapping(uint256 => string) s_tokenIdToUri`: Maps each `tokenId` to its metadata URI.
* **Functions**
  * `constructor()`: Initializes `ERC721("Doggi", "DOG")` and sets `s_tokenCounter = 0`.
  * `mintNft(string memory tokenUri) public`: Stores `tokenUri` at `s_tokenCounter`, calls `_safeMint(msg.sender, s_tokenCounter)`, and increments `s_tokenCounter`.
  * `tokenURI(uint256 tokenId) public view override returns (string memory)`: Returns `s_tokenIdToUri[tokenId]`.

### 2. `MoodNft` (`src/MoodNft.sol`)

Dynamic, fully on-chain ERC-721 collection that stores Base64-encoded SVG data URIs on-chain and renders Base64-encoded JSON metadata directly from `tokenURI()`.

* **Custom Errors**
  * `error MoodNftCantFlipMoodIfNotOwner();`
* **Types & State Variables**
  * `enum mood { HAPPY, SAD }`
  * `uint256 private s_tokenCounter`
  * `string private s_sadSvgImgUri` / `string private s_happySvgImgUri`
  * `mapping(uint256 => mood) s_tokenIdToMood`
* **Functions**
  * `constructor(string memory sadSvgImgUri, string memory happySvgImgUri)`: Initializes `ERC721("Mood Nft", "MN")` and stores both SVG data URIs.
  * `mintNft() public`: Safely mints `s_tokenCounter` to `msg.sender`, initializes `s_tokenIdToMood[s_tokenCounter] = mood.HAPPY`, and increments `s_tokenCounter`.
  * `flipMood(uint256 tokenId) public`: Checks `getApproved(tokenId) != msg.sender && ownerOf(tokenId) != msg.sender` (reverting with `MoodNftCantFlipMoodIfNotOwner` if unauthorized), then toggles `s_tokenIdToMood[tokenId]` between `mood.HAPPY` and `mood.SAD`.
  * `_baseURI() internal pure override returns (string memory)`: Returns `"data:application/json;base64,"`.
  * `tokenURI(uint256 tokenId) public view override returns (string memory)`: Selects `s_happySvgImgUri` or `s_sadSvgImgUri` based on `s_tokenIdToMood[tokenId]` and returns Base64-encoded JSON metadata prefixed with `_baseURI()`.

---

## Repository Structure

```text
ERC721-Marketplace/
├── .github/workflows/test.yml       # CI pipeline: forge fmt, forge build, forge test -vvv
├── broadcast/
│   ├── DeployBasicNft.s.sol/11155111/
│   └── Interactions.s.sol/11155111/ # Sepolia broadcast artifacts
├── images/                          # SVG & image assets (happy.svg, sad.svg, lawn.jpg)
├── metadata/lawn.json               # Sample IPFS metadata JSON
├── script/
│   ├── DeployBasicNft.s.sol         # Deploys BasicNft
│   ├── DeployMoodNft.s.sol          # Reads ./images/{sad,happy}.svg via vm.readFile & deploys MoodNft
│   └── Interactions.s.sol           # MintBasicNft, MintMoodNft, FlipMoodNft (via DevOpsTools)
├── src/
│   ├── BasicNFT.sol                 # BasicNft ERC-721 contract
│   └── MoodNft.sol                  # On-chain dynamic SVG MoodNft ERC-721 contract
├── test/
│   ├── integration/
│   │   ├── BasicNftTest.t.sol       # 3 integration tests (name, symbol, mint + URI)
│   │   └── MoodNftIntegrationTest.sol # 2 integration tests (tokenURI, flipMood to SAD)
│   └── unit/
│       ├── DeployMoodNftTeest.t.sol # 1 unit test (svgtoImgUri conversion)
│       └── MoodNftTest.t.sol        # 1 unit test (mint + view tokenURI)
├── .env.example
├── foundry.toml                     # Remappings, ffi = true, fs_permissions
└── Makefile                         # Build, test, anvil, Sepolia deploy & interaction shortcuts
```

---

## Prerequisites & Installation

1. **Install Foundry:**
   ```bash
   curl -L https://foundry.paradigm.xyz | bash
   foundryup
   ```
2. **Clone with submodules (or initialize submodules after cloning):**
   ```bash
   git clone --recurse-submodules https://github.com/Abhishek688Singh/ERC721-Marketplace.git
   cd ERC721-Marketplace
   ```
   If already cloned without `--recurse-submodules`:
   ```bash
   git submodule update --init --recursive
   ```
   Dependencies in `lib/`: `forge-std`, `openzeppelin-contracts`, and `foundry-devops`.

---

## Configuration & Environment Variables

Copy `.env.example` to `.env` for live testnet deployments and interactions:

```dotenv
SEPOLIA_RPC_URL="YOUR_SEPOLIA_RPC_URL"
MAIN_NET_RPC_URL="MAIN_NET_RPC_URL"
ETHERSCAN_API_KEY="YOUR_ETHERSCAN_API_KEY"
ACCOUNT=default
PRIVATE_KEY_usedForInteraction="YOUR_PRIVATE_KEY_usedForInteraction"
```

### `foundry.toml` Settings
* **Remappings:** `@openzeppelin/contracts=lib/openzeppelin-contracts/contracts`, `@devops=lib/foundry-devops`
* **FFI & File Permissions:** `ffi = true` with read access to `./images/`, `./broadcast`, `./lib/forge-devops`, and `./reports` (required for `DeployMoodNft.s.sol` SVG reads and `DevOpsTools.get_most_recent_deployment` broadcast lookups).

---

## Usage (Build, Test, Coverage, Gas)

```bash
# Compile contracts
forge build

# Run all unit & integration tests
forge test -vvv

# Generate line/statement/branch/function coverage report
forge coverage --report summary

# Run tests with per-function gas usage table
forge test --gas-report

# Format Solidity files
forge fmt
```

---

## Deployment & On-Chain Interactions

### Local Anvil Node

Start Anvil in one terminal:
```bash
make anvil
```

Deploy and interact locally using `Makefile` targets:
```bash
make deploy        # Deploys BasicNft
make mint          # Calls MintBasicNft using latest BasicNft deployment
make deployMood    # Reads ./images/{sad,happy}.svg and deploys MoodNft
make mintMoodNft   # Calls MintMoodNft using latest MoodNft deployment
make flipMoodNft   # Calls FlipMoodNft on tokenId 0 (reads PRIVATE_KEY_usedForInteraction)
```

### Sepolia Testnet

Using `Makefile` (configured with `--account` and `--verify`):
```bash
make deploy ARGS="--network sepolia"
make mint ARGS="--network sepolia"
make deployMood ARGS="--network sepolia"
```

Or directly via `forge script`:
```bash
forge script script/DeployBasicNft.s.sol:DeployBasicNft \
  --rpc-url "$SEPOLIA_RPC_URL" \
  --private-key "$PRIVATE_KEY" \
  --broadcast --verify --etherscan-api-key "$ETHERSCAN_API_KEY"
```

---

## Verified Test, Coverage & Gas Metrics

Measured with `forge Version: 1.7.1` (`Solc 0.8.35`):

### Test Results (`forge test`)
* **4 test suites, 7 tests total — 7 passed, 0 failed, 0 skipped:**
  * `DeployMoodNftTest` (`1` unit test): `testConvertSvgToUri`
  * `MoodNftTest` (`1` unit test): `testViewTokenUri`
  * `BasicNftTest` (`3` integration tests): `testNameIsCorrect`, `testSymbolIsCorrect`, `testCanMintAndHaveBalance`
  * `MoodNftIntegrationTest` (`2` integration tests): `testViewTokenUriIntegration`, `testFlipTokenToSad`

### Coverage (`forge coverage --report summary`)

| File | % Lines | % Statements | % Branches | % Funcs |
| :--- | :--- | :--- | :--- | :--- |
| `src/BasicNFT.sol` | `100.00%` (8/8) | `100.00%` (5/5) | `100.00%` (0/0) | `100.00%` (3/3) |
| `src/MoodNft.sol` | `86.96%` (20/23) | `90.48%` (19/21) | `60.00%` (3/5) | `100.00%` (5/5) |
| **`src/` Subtotal** | **`90.32%` (28/31)** | **`92.31%` (24/26)** | **`60.00%` (3/5)** | **`100.00%` (8/8)** |
| `script/DeployBasicNft.s.sol` | `100.00%` (5/5) | `100.00%` (5/5) | `100.00%` (0/0) | `100.00%` (1/1) |
| `script/DeployMoodNft.s.sol` | `100.00%` (11/11) | `100.00%` (13/13) | `100.00%` (0/0) | `100.00%` (2/2) |
| `script/Interactions.s.sol` | `0.00%` (0/21) | `0.00%` (0/19) | `100.00%` (0/0) | `0.00%` (0/6) |
| **Total** | **`64.71%` (44/68)** | **`66.67%` (42/63)** | **`60.00%` (3/5)** | **`64.71%` (11/17)** |

### Gas Report (`forge test --gas-report`)

| Contract | Function / Metric | Min / Value | Avg | Max |
| :--- | :--- | :--- | :--- | :--- |
| `BasicNft` | `mintNft(string)` | `160,063` | `160,063` | `160,063` |
| `BasicNft` | `tokenURI(uint256)` | `7,929` | `7,929` | `7,929` |
| `MoodNft` | Deployment Cost / Size | `3,529,504` gas / `12,523` bytes | — | — |
| `MoodNft` | `mintNft()` | `93,266` | `93,266` | `93,266` |
| `MoodNft` | `flipMood(uint256)` | `49,282` | `49,282` | `49,282` |
| `MoodNft` | `tokenURI(uint256)` | `97,303` | `142,352` | `227,744` |

---

## Sepolia Deployment Record

Recorded in `broadcast/` (`chainId: 11155111`):

* **`BasicNft` Deployment** (`broadcast/DeployBasicNft.s.sol/11155111/run-latest.json`)
  * Contract Address: `0x53d67365432d7ca31ddbf1b7dfc2159a68125491`
  * Transaction Hash: `0x49fb096615da09b3b30a3d922f555fbf7bbd53bdfb56d6599e31aebf4a622c41`
* **`BasicNft` Mint Interaction** (`broadcast/Interactions.s.sol/11155111/run-latest.json`)
  * Function: `mintNft(string)` on `0x53d67365432d7ca31ddbf1b7dfc2159a68125491`
  * Transaction Hash: `0xfaf4f689939e752289450221138054af1ece42c24e70f976bdf6711561b90f27`

---

## Security & Design Notes

* **Access Control:** `MoodNft.flipMood` enforces `getApproved(tokenId) == msg.sender || ownerOf(tokenId) == msg.sender` and reverts with the custom error `MoodNftCantFlipMoodIfNotOwner()`. Negative/revert unit tests for unauthorized `flipMood` calls and `BasicNft.tokenURI` on nonexistent tokens are good next additions.
* **Metadata JSON Formatting (`MoodNft`):** `MoodNft.tokenURI()` encodes `"discription"` and leaves `name()` unquoted in the JSON string (`{"name":Mood Nft,...}`); if integrating with external indexers/marketplaces (e.g., OpenSea), quote `name()` (`"name":"Mood Nft"`) and use `"description"` with standard `{"trait_type":"...","value":...}` attributes.
* **Missing `vm.stopBroadcast()` in `FlipMoodNft`:** `script/Interactions.s.sol` calls `vm.startBroadcast(ownerKey)` in `flipNftMoodOnContract` without a trailing `vm.stopBroadcast()`.
* **Case-Sensitive Filenames:** Git tracks both `README.md` and `readMe.md` (which collide on case-insensitive macOS/Windows filesystems); consolidating to a single `README.md` is recommended.

---

## License

MIT
