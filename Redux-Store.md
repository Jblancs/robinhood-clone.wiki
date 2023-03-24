# Example Redux State

```javascript

redux_store = {
    session: {
        user: {
            id: 1,
            username: "Demo",
            email: "demo@aa.io",
            portfolio: {
                id: 1,
                user_id: 1,
                buying_power: 10000,
                investments: [{
                    id: 1,
                    ticker: "AAPL",
                    portfolio_id: 1,
                    value: 1000,
                    shares: 10,
                    price_per_share: 100,
                }],
                portfolio_total: 11000
            }
        },
        Portfolio: {
            id: 1,
            user_id: 1,
            buying_power: 10000,
            investments: [{
                id: 1,
                ticker: "AAPL",
                portfolio_id: 1,
                value: 1000,
                shares: 10,
                price_per_share: 100,
            }],
            portfolio_total: 11000,
            history: [
                {
                portfolio_id:1,
                value_at_time:10000,
                date: "2023-03-20"
                },
                {
                portfolio_id:1,
                value_at_time:10500,
                date: "2023-03-19"
                },
            ]
        },
        Investments: {
            AAPL: {
                id: 1,
                ticker: "AAPL",
                portfolio_id: 1,
                value: 1000,
                shares: 10,
                price_per_share: 100,
            }
        },
        Stock: {
            AAPL: {
                ticker: "AAPL",
                name: "Apple Inc.",
                description: "text",
                employees: 10000,
                headquarters: "City, State",
                listed: 1980
            }
        }
    }
}
```