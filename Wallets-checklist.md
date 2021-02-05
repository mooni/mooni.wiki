Here is a list of web3 wallet, with their compatibility with Mooni

## Expected to work

- Metamask
  - [X] Chrome extension
- Metamask Mobile
  - [X] In-app browser
  - [X] Via WC desktop
  - [X] Via WC mobile iOS
  - [ ] Via WC mobile Android
- Trust wallet
  - [X] Via WC desktop
  - [ ] Via WC mobile iOS `Error, redirecting to Trust website`
  - [ ] Via WC mobile Android
- Rainbow wallet
  - [X] Via WC desktop
  - [X] Via WC mobile iOS
  - [ ] Via WC mobile Android
- Crypto.com DeFi Wallet
  - [ ] Via WC desktop `Stuck on eth_sign popup`
- Alpha Wallet
  - [ ] In-App browser
  - [ ] Via WC desktop: `Error with signature`
- Status.im
  - [ ] In-App browser
  - [ ] Via WC desktop
  - [ ] Via WC mobile iOS `Error, redirecting to Trust website`
  - [ ] Via WC mobile Android

- [ ] Portis
- [ ] Ledger
- [ ] Fortmatic

## Not expected to work

## Wallets with no support of Wallet Connect

- Coinbase Wallet

## Wallets that doesn't follow web3 standards


## Smart wallets
Some technical limitations from 3rd party provider makes only able to support Externally Owned Accounts and not smart contract accounts.

List of smart contract wallets:
- Gnosis Safe
- Argent
- Monolith
- Pillar wallet

When we will support smart accounts, we will have to implement signatures with [EIP 1271](https://github.com/ethereum/EIPs/blob/master/EIPS/eip-1271.md)

### Notes
Signature requests via Wallet Connect shows on mobile as hex, so users cannot read and verify what's inside the message. 