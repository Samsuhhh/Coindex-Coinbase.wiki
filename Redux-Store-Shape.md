**_TENTATIVE_  'Coindex-ss' (Coinbase clone) Store shape:**

```js

store = {
    session: {
        user: {
            userData,
            wallets: {
                [wallet.asset_type]: walletData, (note: each wallet will have their respective data)
            },
            card: {allCurrentUserCardData}
        }, 
        transactions: {
            [transactionId]: {
                transactionType: str(buy/sell),
                amount: int(transactionAmount),
                cashValue: int(cashValue),
                assetType: str(assetName/symbol),
                wallet: {involved wallet's data},
                singleCard: { singleCardData (really only singleCard.last_four_digits)}
            }
        },
    },

    coins: {
        allCoins: {
            [coinId]: {
                coinData
            }
        },
        singleCoin: {
            coinData(coinId, symbol, price, marketCap )
        }
    }
}
```