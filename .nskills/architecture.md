# Architecture

## Dependency Graph

```mermaid
graph TD
  1fb82da3["Erc721-stylus (erc721-stylus)"]
  fb2845a5["Frontend-scaffold (frontend-scaffold)"]
  b3d6aefa["Wallet-auth (wallet-auth)"]
  1fb82da3 --> fb2845a5
  fb2845a5 --> b3d6aefa
```

## Execution / Implementation Order

1. **Erc721-stylus** (`1fb82da3`)
2. **Frontend-scaffold** (`fb2845a5`)
3. **Wallet-auth** (`b3d6aefa`)
