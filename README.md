# NFT Marketplace

A minimal, gas-efficient NFT marketplace smart contract built with **Solidity** and the **Foundry** toolchain. Sellers list any ERC-721 token for a fixed price in ETH; buyers purchase it directly, with funds settled instantly to the seller.

## Features

- **List** an owned ERC-721 NFT for a fixed ETH price.
- **Buy** a listed NFT by sending the exact listed price; the NFT and payment are swapped atomically.
- **Cancel** an active listing (only by the original seller).
- **No custody / no escrow** — the NFT stays in the seller's wallet (via `approve`/`setApprovalForAll`) until it's sold, reducing the contract's attack surface.
- **Reentrancy protected** with OpenZeppelin's `ReentrancyGuard` on every state-changing function.

## Tech Stack

- [Solidity](https://soliditylang.org/) `0.8.28`
- [Foundry](https://book.getfoundry.sh/) (Forge, Cast, Anvil)
- [OpenZeppelin Contracts](https://docs.openzeppelin.com/contracts) (`ERC721`, `IERC721`, `Ownable`, `ReentrancyGuard`)

## Project Structure

```
src/
  NFTMarketplace.sol      # Marketplace contract
test/
  NFTMarketplace.t.sol    # Foundry unit tests (Forge-std)
.github/workflows/
  test.yml                # CI: forge fmt --check, forge build, forge test
foundry.toml              # Foundry configuration
```

## Contract Overview — `NFTMarketplace.sol`

| Function | Description |
|---|---|
| `listNFT(nftAddress, tokenId, price)` | Lists an NFT the caller owns. Reverts if `price == 0` or the caller isn't the token owner. |
| `buyNFT(nftAddress, tokenId)` | Pays the exact listed price, transfers the NFT to the buyer, and forwards the ETH to the seller. Reverts if there's no listing or the value sent doesn't match the price. |
| `cancelList(nftAddress, tokenId)` | Removes an active listing. Reverts if the caller isn't the seller who created it. |

Listings are stored in a `mapping(address => mapping(uint256 => Listing))`, keyed by NFT contract address and token ID, and each emits a matching event (`NFTListed`, `NFTSold`, `NFTCancelled`) for off-chain indexing.

## Getting Started

### Prerequisites

- [Foundry](https://book.getfoundry.sh/getting-started/installation) installed (`forge`, `cast`, `anvil`)

### Install

```shell
git clone --recurse-submodules <your-repo-url>
cd NTFMarketplace
```

If you already cloned without `--recurse-submodules`, fetch the submodules (`forge-std`, `openzeppelin-contracts`) with:

```shell
git submodule update --init --recursive
```

## Usage

```shell
# Compile contracts
forge build

# Run the full test suite
forge test -vvv

# Check test coverage
forge coverage

# Check formatting
forge fmt --check
```

## Testing

The suite in [`test/NFTMarketplace.t.sol`](test/NFTMarketplace.t.sol) covers 11 scenarios against a mock ERC-721 token, including:

- Minting and ownership setup
- Reverts for a zero price, a non-owner lister, and a non-owner cancel attempt
- Successful listing, cancellation, and purchase flows
- Reverts for buying an unlisted NFT and for an incorrect payment amount
- Correct NFT ownership transfer and correct ETH settlement to the seller after a sale

```shell
forge test
```

```
Ran 11 tests for test/NFTMarketplace.t.sol:NFTMarketplaceTest
Suite result: ok. 11 passed; 0 failed; 0 skipped
```

Line, statement, and function coverage are at 100%; branch coverage is 91.67% (11/12) — the single uncovered branch is the failure path of the ETH transfer to the seller, which would require a seller contract that rejects plain ETH transfers to trigger.

## Continuous Integration

Every push and pull request runs through [GitHub Actions](.github/workflows/test.yml): build and the full test suite.

## Roadmap

This repository currently covers only the on-chain layer. A frontend and a backend are planned next, to turn this into a full-stack dApp:

- **Frontend** — a web UI (wallet connect, browse/list/buy NFTs) talking directly to the contract.
- **Backend** — an indexer/API over the `NFTListed`, `NFTSold`, and `NFTCancelled` events for fast listing queries and history.

## Possible Improvements

- Add a marketplace fee and `onlyOwner`-gated admin functions (the contract already inherits `Ownable`, unused today).
- Add a pull-payment pattern as a fallback if the direct ETH forward to the seller ever fails.
- Support ERC-2981 royalties.

## License

MIT
