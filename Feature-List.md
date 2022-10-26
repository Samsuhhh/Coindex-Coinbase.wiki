| Core Features  | Create |  Read  | Update | Delete |
|----------------|--------|--------|--------|--------|
| Cards          | ✅     | ✅    | ✅     | ✅     |
| Transactions   | ✅     | ✅    | ❌     | ✅     |
| Wallet         | ✅     | ✅    | ❌     | ✅     |
| Users          | ✅     | ✅    | ❌     | ❌     |
| Dashboard      | ❌     | ✅    | ❌     | ❌     |
| Explore        | ❌     | ✅    | ❌     | ❌     |


| Bonus Features | Create |  Read  | Update | Delete |
|----------------|--------|--------|--------|--------|
| User Profile   | ❌     | ✅    | ✅     | ❌     |
| Watchlist      | ❌     | ✅    | ✅     | ❌     |
| Recent Activity| ❌     | ✅    | ✅     | ❌     |
| Search         | ✅     | ✅    | ❌     | ❌     |
| Crypto news    | ❌     | ✅    | ❌     | ❌     |
| Portfolios     | ✅     | ✅    | ✅     | ✅     |



##

## Debit/Credit Cards
- Add a debit/credit card to the registered account for purchasing/selling assets.
- Edit an existing debit/credit card.
- Remove any existing debit/credit cards linked to your account.
- Interactive modal to add or update card information. 

## Transactions
- Buy assets with a debit/credit card on file through an easy to use modal. Updates overall/wallet balance.
- On the same modal (different tab), sell assets the registered user owns. Updates overall/wallet balance.
- Transaction history will be a feed of all transactions completed in the account's history.

## Wallets
- Each crypto asset you own will have its own unique wallet address.
  - ie: BTC will have a specific BTC wallet.
- Your wallets/assets will be easily accessible on the dashboard.

## Users
- Some pages accessible without login (limited permissions).
- Unregistered users will be able to sign up for a Coindex account.
- Demo user with full permissions available on Login page.
- Sign in and out.
- Display username and user information in dropdown menu.

## Dashboard
- The 'home page' after a user logs in will be the dashboard.
- Displays 'your balance' and other assets you own. 
- Watchlist will be in the dashboard as well (stretch).
- Crypto news feed will be under dashboard (stretch).

## Explore
- List of all crypto currencies available.
- Each listed asset will have the asset name, market cap, and total supply.
- Clicking an asset in the explore list will take you to the asset details page with more detailed information.

## 

## Stretch Goals

### User Profiles
- Allow user to update and edit user information.

### Watchlist
- Allow users to add assets from the explore page to the watchlist.
- Watchlist will render dynamically on the dashboard.
( will need to update DB schema and add a watchlist table)

### Recent Activity
- Any recent transactions will be listed in a Recent Activity feed.

### Search
- Ability to search through the explore page for specific assets a user is looking for.
- Search by name or by different metrics. 
  - ie: Search by market cap or total supply.

### Crypto News
- Like the target website, there will be a crypto news feed under the dashboard.

## Portfolios
- Ability to split assets into different portfolios.
- A reoccurring asset in the general account will need a unique wallet address for each occurrence.
  - ie: if two different portfolios have BTC in their assets, the BTC wallet address for each portfolio will be unique.



