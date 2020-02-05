# Portfolio Monitor API Documentation

## List Bitmex Accounts

Lists the bitmex account(s) for the currently logged in user

```
GET /api/bitmex_accs
```

### Response

```ts
modules.exports = {
    "cumulative": {
        "returnSinceInception": {
            "percent": integer,
            "usd": float,
            "btc": float,
        },
        "earnedThisMonth": {
            "percent": integer,
            "usd": float,
            "btc": float,
        },
        "earnedPast7Days": {
            "percent": integer,
            "usd": float,
            "btc": float,
        },
        "earnedPast24Hrs": {
            "percent": integer,
            "usd": float,
            "btc": float,
        },
        "paperGains": {
            "percent": integer,
            "usd": float,
            "btc": float,
        },
        "currentLeverage": float,
        "openPosition": integer,
        "liquidationPrice": float,
        "avgEntryPrice": float,
        "balance": {
            "usd": float,
            "btc": float,
        }
    },
    "bitmexAccs": [
        {
            // @formula: walletBalance - bitmexAcc.depositBtc
            // @server provides: walletBalance(from last hourly query) and bitmexAcc.depositBtc
            // @frontend calculates: usd value (based on current rate from ws) and percentage
            "returnSinceInception": {
                "percent": integer,
                "usd": float,
                "btc": float,
            },
            // @formula: walletBalanceNow - walletBalance30Days
            // @server provides: walletBalance and walletBalance30Days before today
            // @frontend calculates: usd value and percentage
            // initially comes from the last recorded hourly query
            // will be updated by BitMex WS
            "earnedThisMonth": {
                "percent": integer,
                "usd": float,
                "btc": float,
            },
            // @formula: walletBalanceNow - walletBalance7Days
            // @server provides: walletBalance and walletBalance7Days before today
            // @frontend calculates: usd value and percentage
            "earnedPast7Days": {
                "percent": integer,
                "usd": float,
                "btc": float,
            },
            // @formula: walletBalanceNow - walletBalance24Hours
            // @server provides: walletBalance and walletBalance24Hours before today
            // @frontend calculates: usd value and percentage
            "earnedPast24Hrs": {
                "percent": integer,
                "usd": float,
                "btc": float,
            },
            // Provided by backend through ws in "margin" topic with "unrealisedPnl" key
            // Percentage will be calculated against walletBalance
            "paperGains": {
                "percent": integer,
                "usd": float,
                "btc": float,
            },
            // @formula: paperGains / marginBalance
            // @server provides: paper gains and marginBalance from "margin" topic
            // @frontend calculates: leverage
            "currentLeverage": float,
            // Provided by backend through ws in "position" topic with "currentQty" key
            "openPosition": integer,
            // Provided by backend through ws in "position" topic with "liquidationPrice" key
            "liquidationPrice": float,
            // Provided by backend through ws in "position" topic with "avgEntryPrice" key
            "avgEntryPrice": float,
            // Provided by backend through ws in "margin" topic with "walletBalance" key
            "balance": {
                "usd": float,
                "btc": float,
            },
            "notes": string
        }   
    ]
}
```

