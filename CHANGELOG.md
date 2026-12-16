# Changelog

## 0.4.0 (2026-12-16)

### Breaking

- Removed `radius` and `radius-testnet` from the CAIP-2 network map. The Radius chain (723487) is being taken offline. Configs that reference `network: "radius"` will no longer match any accepted asset and must be updated to `"base"` or `"solana"`.

### Changed

- Updated `AcceptedAsset.network` JSDoc to list `"base"` and `"solana"` only.
- Removed Radius from the network reference table, assets doc, and facilitator description in the README.

## 0.3.0

- Initial public release with Base, Solana, and Radius support.
