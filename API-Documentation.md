# Portfolio Monitor API Documentation

## List Bitmex Accounts

Lists the bitmex account(s) for the currently logged in user

```
GET /api/bitmex_accs
```

### Response

```json
{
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
        }   
    ]
}
```

