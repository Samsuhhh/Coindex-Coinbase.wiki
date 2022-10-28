**_TENTATIVE_  'Coindex-ss' (Coinbase clone) Store shape:**

```js
store = {
    session: {
        user: {
            userData,
            wallets: [wallet.assetType?]: {walletData},
            transactions: {transactionData}
        }
    },

    assets: {
        allAssets: {
            [assetId]: {
                assetData
            }
        },
        singleAsset: {
            assetId: int(assetId),
            symbol: str(assetSymbol),
            price: int(assetCurrPrice),
            supply: int(assetSupply),
            marketCap: int(assetMarketCap)
        }
    },

    transactions: {
        [transactionId]: {
            transactionType: str(buy/sell),
            amount: int(transactionAmount),
            cashValue: int(cashValue),
            assetType: str(assetName/symbol),
            cardType: str(cardType),
            userId: current_user.id,
        }
    },

    wallets: {
        [walletId]: {
            address,
            user_id,
            [assetId]: {assetData}
            cashValue
        }
    }
}
```