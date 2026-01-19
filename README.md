# LuxeVerify

A Clarity smart contract on the Stacks blockchain that mints unique non-fungible tokens (NFTs) tied to luxury assets, serving as an immutable, on-chain certificate of authenticity and provenance.

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Technical Specifications](#technical-specifications)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Usage](#usage)
- [Contract Functions](#contract-functions)
- [Deployment Guide](#deployment-guide)
- [Testing](#testing)
- [Security Notes](#security-notes)
- [License](#license)

## Overview

LuxeVerify addresses the growing problem of counterfeit luxury goods by providing a blockchain-based solution for authenticating and tracking ownership of high-value assets. Each luxury item is represented by a unique NFT that contains verifiable metadata about the asset's origin, authenticity, and ownership history.

By leveraging the Stacks blockchain and Bitcoin's security through Proof of Transfer (PoX), LuxeVerify provides an immutable and tamper-proof record that brands, retailers, and consumers can trust.

### Use Cases

- **Luxury Brands**: Issue digital certificates of authenticity for products
- **Resellers**: Verify authenticity before purchasing pre-owned luxury items
- **Consumers**: Prove ownership and authenticity when selling or insuring items
- **Insurers**: Validate claims with verifiable provenance records
- **Auction Houses**: Authenticate items and track complete ownership history

## Features

- **NFT Minting**: Create unique non-fungible tokens for each luxury asset
- **Provenance Tracking**: Record and query the complete ownership history of assets
- **Metadata Storage**: Store essential asset information including brand, model, serial number, and certification date
- **Transfer Mechanism**: Secure transfer of ownership between verified parties
- **Authority Management**: Designated authorities (brands/verifiers) can issue authenticity certificates
- **Query Functions**: Read-only functions to verify authenticity and retrieve asset details
- **Event Logging**: Track all significant contract interactions for audit purposes

## Technical Specifications

| Specification | Details |
|--------------|---------|
| Blockchain | Stacks |
| Language | Clarity (Version 3) |
| Token Standard | SIP-009 (Non-Fungible Token) |
| Epoch | Latest |
| Bitcoin Security | Proof of Transfer (PoX) |

### Architecture

```
LuxeVerify/
├── README.md
├── .gitignore
└── LuxeVerify_contract/
    ├── Clarinet.toml           # Project configuration
    ├── contracts/
    │   └── LuxeVerify.clar     # Main smart contract
    ├── tests/
    │   └── LuxeVerify.test.ts  # Test suite
    ├── settings/
    │   ├── Devnet.toml         # Local development settings
    │   ├── Testnet.toml        # Testnet deployment settings
    │   └── Mainnet.toml        # Mainnet deployment settings
    ├── package.json
    ├── tsconfig.json
    └── vitest.config.js
```

## Prerequisites

Before you begin, ensure you have the following installed:

- **Clarinet**: Stacks development toolkit (v2.0 or later)
  ```bash
  # Install via Homebrew (macOS)
  brew install clarinet

  # Or via npm
  npm install -g @hirosystems/clarinet
  ```

- **Node.js**: Version 18.0 or later
  ```bash
  node --version
  ```

- **Git**: For version control
  ```bash
  git --version
  ```

## Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd LuxeVerify
   ```

2. **Navigate to the contract directory**
   ```bash
   cd LuxeVerify_contract
   ```

3. **Install dependencies**
   ```bash
   npm install
   ```

4. **Verify Clarinet installation**
   ```bash
   clarinet --version
   ```

5. **Check contract syntax**
   ```bash
   clarinet check
   ```

## Usage

### Local Development Console

Launch the Clarinet console for interactive testing:

```bash
cd LuxeVerify_contract
clarinet console
```

### Example Interactions

Once in the Clarinet console, you can interact with the contract:

**Mint a new luxury asset NFT:**
```clarity
(contract-call? .LuxeVerify mint-asset
  u1
  "Rolex"
  "Submariner"
  "SN123456789"
  "https://example.com/metadata/1")
```

**Transfer ownership:**
```clarity
(contract-call? .LuxeVerify transfer-asset
  u1
  'ST1SJ3DTE5DN7X54YDH5D64R3BCB6A2AG2ZQ8YPD5)
```

**Check asset authenticity:**
```clarity
(contract-call? .LuxeVerify get-asset-info u1)
```

**Get ownership history:**
```clarity
(contract-call? .LuxeVerify get-provenance u1)
```

### Integration Example (JavaScript/TypeScript)

```typescript
import {
  makeContractCall,
  broadcastTransaction,
  stringAsciiCV,
  uintCV
} from '@stacks/transactions';

const mintAsset = async () => {
  const txOptions = {
    contractAddress: 'ST1PQHQKV0RJXZFY1DGX8MNSNYVE3VGZJSRTPGZGM',
    contractName: 'LuxeVerify',
    functionName: 'mint-asset',
    functionArgs: [
      uintCV(1),
      stringAsciiCV('Rolex'),
      stringAsciiCV('Submariner'),
      stringAsciiCV('SN123456789'),
      stringAsciiCV('https://example.com/metadata/1')
    ],
    senderKey: '<your-private-key>',
    network: 'testnet',
  };

  const transaction = await makeContractCall(txOptions);
  const broadcastResponse = await broadcastTransaction(transaction);
  console.log('Transaction ID:', broadcastResponse.txid);
};
```

## Contract Functions

### Public Functions

| Function | Description | Parameters | Returns |
|----------|-------------|------------|---------|
| `mint-asset` | Mints a new NFT for a luxury asset | `asset-id`, `brand`, `model`, `serial-number`, `metadata-uri` | `(response bool uint)` |
| `transfer-asset` | Transfers asset ownership to a new address | `asset-id`, `recipient` | `(response bool uint)` |
| `burn-asset` | Burns an asset NFT (restricted) | `asset-id` | `(response bool uint)` |
| `update-metadata` | Updates the metadata URI for an asset | `asset-id`, `new-uri` | `(response bool uint)` |
| `add-authority` | Adds a new authorized issuer (admin only) | `authority-address` | `(response bool uint)` |
| `remove-authority` | Removes an authorized issuer (admin only) | `authority-address` | `(response bool uint)` |

### Read-Only Functions

| Function | Description | Parameters | Returns |
|----------|-------------|------------|---------|
| `get-asset-info` | Retrieves complete asset information | `asset-id` | `(optional {brand, model, serial, owner, uri})` |
| `get-owner` | Returns the current owner of an asset | `asset-id` | `(optional principal)` |
| `get-provenance` | Returns the ownership history | `asset-id` | `(list principal)` |
| `is-authentic` | Checks if an asset is verified | `asset-id` | `bool` |
| `get-asset-count` | Returns total minted assets | none | `uint` |
| `is-authority` | Checks if an address is an authorized issuer | `address` | `bool` |

### Error Codes

| Code | Constant | Description |
|------|----------|-------------|
| `u100` | `err-not-authorized` | Caller is not authorized to perform this action |
| `u101` | `err-asset-exists` | Asset with this ID already exists |
| `u102` | `err-asset-not-found` | Asset does not exist |
| `u103` | `err-not-owner` | Caller is not the asset owner |
| `u104` | `err-invalid-metadata` | Metadata URI is invalid or empty |
| `u105` | `err-transfer-failed` | Asset transfer failed |

## Deployment Guide

### Local Development (Devnet)

1. **Start the local devnet:**
   ```bash
   cd LuxeVerify_contract
   clarinet devnet start
   ```

2. **Deploy contracts:**
   ```bash
   clarinet deployments apply -p deployments/default.devnet-plan.yaml
   ```

3. **Access local services:**
   - Stacks API: `http://localhost:3999`
   - Stacks Explorer: `http://localhost:8000`
   - Bitcoin Explorer: `http://localhost:8001`

### Testnet Deployment

1. **Configure testnet settings:**
   Edit `settings/Testnet.toml` with your deployment wallet.

2. **Generate deployment plan:**
   ```bash
   clarinet deployments generate --testnet
   ```

3. **Deploy to testnet:**
   ```bash
   clarinet deployments apply -p deployments/default.testnet-plan.yaml
   ```

4. **Verify deployment:**
   - Check deployment on [Stacks Testnet Explorer](https://explorer.stacks.co/?chain=testnet)

### Mainnet Deployment

1. **Security audit:** Ensure the contract has been thoroughly audited before mainnet deployment.

2. **Configure mainnet settings:**
   Edit `settings/Mainnet.toml` with your production wallet.

3. **Generate deployment plan:**
   ```bash
   clarinet deployments generate --mainnet
   ```

4. **Review and deploy:**
   ```bash
   clarinet deployments apply -p deployments/default.mainnet-plan.yaml
   ```

5. **Verify on mainnet:**
   - Check deployment on [Stacks Explorer](https://explorer.stacks.co)

## Testing

### Run Test Suite

```bash
cd LuxeVerify_contract
npm test
```

### Run Tests with Coverage

```bash
npm run test:coverage
```

### Run Specific Tests

```bash
npm test -- --grep "mint"
```

### Test File Structure

Tests are located in `LuxeVerify_contract/tests/LuxeVerify.test.ts` and use the Vitest framework with Clarinet's simnet environment.

```typescript
import { describe, expect, it } from "vitest";

const accounts = simnet.getAccounts();
const deployer = accounts.get("deployer")!;
const wallet1 = accounts.get("wallet_1")!;

describe("LuxeVerify", () => {
  it("should mint a new asset", () => {
    const { result } = simnet.callPublicFn(
      "LuxeVerify",
      "mint-asset",
      [/* args */],
      deployer
    );
    expect(result).toBeOk(/* expected */);
  });
});
```

## Security Notes

### Access Control

- Only authorized addresses can mint new asset NFTs
- Asset transfers require owner signature
- Admin functions are restricted to the contract deployer
- Authority management is limited to contract administrators

### Best Practices

1. **Key Management**: Store private keys securely; never commit them to version control
2. **Metadata Integrity**: Store asset metadata on decentralized storage (IPFS, Arweave) for immutability
3. **Input Validation**: All inputs are validated before processing
4. **Upgrade Strategy**: Consider implementing a proxy pattern for future upgrades

### Audit Recommendations

Before mainnet deployment:

- Conduct a professional security audit
- Perform extensive testnet testing
- Verify all access control mechanisms
- Test edge cases and failure scenarios
- Review gas optimization

### Known Considerations

- NFTs are non-transferable once burned
- Metadata URIs should point to immutable storage
- Contract does not support batch operations (future enhancement)
- Ownership history is limited by blockchain storage constraints

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/new-feature`)
3. Commit your changes (`git commit -m 'Add new feature'`)
4. Push to the branch (`git push origin feature/new-feature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

---

For questions, issues, or feature requests, please open an issue in the repository.
