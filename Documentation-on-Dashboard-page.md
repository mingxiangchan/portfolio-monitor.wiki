## Side Bar
1. 9444.5
    * Current price of XBTUSD
    * Accessed from BitMex WebSocket "trade" topic
2. 62.5 (0.67%)
    * Current Price of XBTUSD - Today's Opening Price
* Today's Opening Price
    * BitMex API /trade/bucketed
    * <https://testnet.bitmex.com/api/v1/trade/bucketed?binSize=1d&partial=false&symbol=XBTUSD&count=1&reverse=true>

***

### Graph

1. BTC Price
    * Current price of XBTUSD (Refer to 9444.5 in Sidebar)
2. BTC Balance
    * walletBalance from BitMex WebSocket "margin" topic
3. USD Balance
    * walletBalance * BTC Price

### Card

1. return since inception
    * BTC Balance - History Balance (recorded constant when BitMex account was created)
2. Earned this month
    * BTC balance - Balance 1 month ago
3. Earned past 7 days
    * BTC balance - Balance 7 days ago
4. Earned past 24 hours
    * BTC balance - Balance 24 hours ago
5. Paper gains
    * unrealisedPnl from BitMex WebSocket "margin" topic
6. Current leverage
    * unrealisedPnl / marginBalance
    * marginBalance
        * from BitMex WebSocket "margin" topic
7. Open position
    * currentQty from BitMex WebSocket "positions" topic
8. liquidation price
    * liquidationPrice from BitMex WebSocket "positions" topic
9. average entry price
    * avgEntryPrice from BitMex WebSocket "positions" topic
10. Balance
    * walletBalance from BitMex WebSocket "margin" topic

***

## Frontend

1. Initiates a socket connection to Backend, subscribing to two topics.
    * Hourly broadcast that notifies the latest 1 month worth of hourly **walletBalance**.
    * Notifies updates for DB rows.
2. Initiates a socket to BitMex, subscribing to one topic, "trade".
    * Notifies updates for current XBTUSD price.
3. Make an API call to BitMex, retrieving today's open price.
    * <https://testnet.bitmex.com/api/v1/trade/bucketed?binSize=1d&partial=false&symbol=XBTUSD&count=1&reverse=true>