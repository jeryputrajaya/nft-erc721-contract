# NFT ERC721 Contract — Since 2022

An ERC721 NFT collection smart contract that I have studied and used
with Remix IDE since 2022. It is built on OpenZeppelin contracts and
follows the mint-and-reveal collection pattern that was widely used
in the 2022 NFT era.

I am keeping this project public as part of my portfolio to show where
my blockchain journey started, and how it connects to what I am
building now.

## Features

- Paid public mint with a maximum supply of 10,000 tokens
- Maximum mint amount per transaction
- Reveal mechanic with a not-revealed metadata URI
- Pause switch for minting
- Owner-only withdraw of contract funds
- `walletOfOwner` helper to list a wallet's token IDs
- ERC721Enumerable support for on-chain enumeration

## How to deploy with Remix

1. Open Remix IDE and load `NFT.sol`
2. Compile with Solidity 0.8.x
3. Deploy with constructor parameters: collection name, symbol,
   base URI (metadata folder), and not-revealed URI
4. Set the mint price with `setCost` before opening the mint
5. Call `reveal` when the collection is ready to be revealed

## Security notes

- Sensitive functions (`setCost`, `setBaseURI`, `pause`, `reveal`,
  `withdraw`) are restricted to the contract owner with `onlyOwner`
- The default mint cost in the code is `300 ether`, which must be
  changed before deployment — especially on Polygon, where it would
  mean 300 POL per mint
- This is a 2022-era contract kept for learning and portfolio
  purposes; it should be reviewed and tested on a testnet before
  any mainnet use

## What I learned

- The ERC721 standard and NFT metadata structure
- Owner access control in smart contracts
- Mint mechanics, supply caps, and reveal flows
- Deploying and interacting with contracts through Remix IDE

## Network

- Target network: **Polygon** (low gas fees)
- Testing first on the Polygon Amoy testnet

## Tech

- Solidity 0.8.x
- OpenZeppelin Contracts (ERC721, ERC721Enumerable, Ownable)
- Remix IDE

## Author

Jery Putra Jaya — Informatics Engineering student, Universitas Bengkulu.
Interested in blockchain and cybersecurity.
