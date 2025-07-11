# Adding new token
The JSON schema for the tokens includes: address, name, decimals, symbol, logoURI, official homepage, MarketCap link, existing Markets.

Follow the steps below to add a new token：
1) Fork this repo.
2) change the JSON file `tokenlist.json`, adding such as: (PLEASE DO NOT REMOVE EXISITING TOKENS)
```
{
      "address": "TR4jhM7ZvM6hWK5jJKezB7UFqZbEJYkecp",
      "symbol": "USD1",
      "name": "USD1",
      "decimals": 6,
      "logoURI": "ipfs://bafybeiht2hm7vw64bef3xm7sfdvi-wym6nolfj3uracgj7xnyj2xldsrwd4",
      "homepage": "https://www.geckoterminal.com/",
      "MarketCapLink": "https://coinmarketcap.com/",
      "existingMarkets": [
          {
              "source": "USD",
              "USA": [
                  "USD1/USDT",
              ]
          },
          {
              ]
          }
    ]
}
```
* `address`[Required]: your token address.
* `symbol`[Required]: your token symbol.
* `name`[Required]: your token name.
* `logoURI`[Required]: the logo URI of your token.
* `homepage`[Required]: the home page of your token.
* `MarketCapLink`[Optional]: the coinmarketcap or coingecko link for your token.
* `existingMarkets`[Required]: where to trade with your token.
3) Submit PR with the changed JSON file.


