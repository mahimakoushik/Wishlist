# Wishlist

## Project Description
The Wishlist contract enables users to create and manage wishlists on the Stellar blockchain. It allows addresses to store their desired items, creating a permanent and verifiable record of wishlist contents. This provides a transparent way to track items that users want to purchase or receive as gifts. The contract uses minimal storage to keep costs low while ensuring data persistence.

This contract is perfect for individuals, families, or gift registry services that want to maintain permanent wishlists. Unlike traditional wishlist systems that can be lost when services shut down, this blockchain-based solution ensures that your wishlist is stored permanently and can be accessed from anywhere. The contract is ideal for personal wishlists, gift registries, wedding registries, birthday wishlists, or any scenario where you want to maintain a permanent record of desired items.

**Key Benefits:**
- **Permanent Storage**: Wishlists are stored permanently on the blockchain
- **No Data Loss**: Wishlist items cannot be lost or accidentally deleted
- **Shareable**: Wishlists can be shared with friends and family
- **Verifiable**: All wishlist entries are cryptographically verifiable
- **Decentralized**: No dependency on a central server or service
- **Cost-Effective**: Low storage costs for maintaining wishlists

![Contract Explorer](img/contract-explorer.png)

**Contract Address:** `CCEDIZWPQ6ZHYYII2RCJOMVFRNKO55LEGZQSQ6M47DW5WQJNYDCXOD2W`

**View on Stellar Expert:** [https://stellar.expert/explorer/testnet/contract/CCEDIZWPQ6ZHYYII2RCJOMVFRNKO55LEGZQSQ6M47DW5WQJNYDCXOD2W](https://stellar.expert/explorer/testnet/contract/CCEDIZWPQ6ZHYYII2RCJOMVFRNKO55LEGZQSQ6M47DW5WQJNYDCXOD2W)

## Features
- Simple getter function to retrieve wishlist items
- Simple setter function to add items to wishlist
- Basic storage model using address-to-item mapping
- Minimal, gas-efficient logic

## Building the Contract

To build use:
```bash
stellar contract build
```

## Deploy to Testnet
Run:

```bash
stellar contract deploy \
  --wasm target/wasm32v1-none/release/project-16.wasm \
  --source-account alice \
  --network testnet \
  --alias project-16
```


