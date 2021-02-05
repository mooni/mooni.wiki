Here is a list of web3 wallet, with their compatibility with Mooni

## Expected to work

- Metamask
  - [X] Chrome extension
- Metamask Mobile
  - [X] In-app browser
  - [X] Via WC desktop
  - [X] Via WC mobile iOS
  - [ ] Via WC mobile Android *Wrong network ID returned [see issue](https://github.com/MetaMask/metamask-mobile/issues/2202)*
- Trust wallet
  - [X] Via WC desktop
  - [ ] Via WC mobile iOS *almost works, but redirects to Trust wallet web page after login successful* 
  - [ ] Via WC mobile Android
- Rainbow wallet
  - [X] Via WC desktop
  - [X] Via WC mobile iOS
  - [ ] Via WC mobile Android
- Crypto.com DeFi Wallet
  - [ ] Via WC desktop *Stuck on signature popup without being able to accept*
- Alpha Wallet
  - [ ] In-App browser *Throws `undefined` error*
  - [X] Via WC desktop 
- Status.im
  - [X] In-App browser

## TODO

- Ledger
Ledger wallet can be used through Metamask, but we plan to directly support Ledger without Metamask.

## Not expected to work

### Wallets with no support of Wallet Connect

- Coinbase Wallet

### Smart wallets
Some technical limitations from 3rd party provider makes only able to support Externally Owned Accounts and not smart contract accounts.

List of smart contract wallets:
- Gnosis Safe
- Argent
- Monolith
- Pillar wallet

When we will support smart accounts, we will have to implement signatures with [EIP 1271](https://github.com/ethereum/EIPs/blob/master/EIPS/eip-1271.md)

### Other

- Portis and Fortmatic: Centralized wallet, have not been updated for a while, not open source anymore, not following state-of-the art web3 specifications.

## Notes

By using native iOS browsers and connecting via WalletConnect, there is often problems with link redirecting to wallet web pages or to the store.