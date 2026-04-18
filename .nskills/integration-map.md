# Integration Map

How components connect and what data flows between them.

### Erc721-stylus --> Frontend-scaffold

- **Source**: Erc721-stylus (`1fb82da3`)
  - Output ports: NFT Contract (contract)
- **Target**: Frontend-scaffold (`fb2845a5`)
  - Input ports: Contract ABI (contract), Network Config (config)

### Frontend-scaffold --> Wallet-auth

- **Source**: Frontend-scaffold (`fb2845a5`)
  - Output ports: App Context (config)
- **Target**: Wallet-auth (`b3d6aefa`)
  
