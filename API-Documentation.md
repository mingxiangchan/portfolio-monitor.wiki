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
        },
        "notes": string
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
            // walletBalanceNow - walletBalance30Days
            // initially comes from the last recorded hourly query
            // will be updated by BitMex WS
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
            },
            "notes": string
        }   
    ]
}
```

