**_TENTATIVE_  'Coindex-ss' (Coinbase clone) Store shape:**

```js

store = {
    session: {
        user: {
            userData,
            },
            wallets: {
                [wallet.asset_type]: walletData, (note: each wallet will have their respective data)
                },
            card: {allCurrentUserCardData},
       
        transactions: {
            [transactionId]: {
                transactionType: str(buy/sell),
                amount: str(transactionAmount),
                cashValue: str(cashValue),
                assetType: str(assetName/symbol),
                wallet_address: str(address),
            }
          }, 
        },
    },

    assets: {
        allAssets: {
            [assetType]: {assetData}
        },
        singleAsset: {
            [assetType]: {assetData}
        }
    }
}
```