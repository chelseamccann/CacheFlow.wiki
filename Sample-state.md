```{
  entities: {
    users: {
      12: {
        id: 12,
        username: "NicoleLapin",
        email: "NicoleLapin@RB.com",        
      },
      5: {
        id: 5,
        username: "JordanBelfort",
        email: "JordanBelfort@WolfOfWallStreet.com",  
      }
    },
    tickers: {
      1: {
        id: 1,
        symbol: "AAPL",
        name: "Apple",
        price: 220.85,
      },
      2: {
        id: 2,
        symbol: "RCL",
        name: "Royal Carribean Cruises Ltd.",
        price: 109.66,
      },
      3: {
        id: 3,
        symbol: "GOOG",
        name: "Alphabet",
        price: 1245.94,
      }
    },
    userWatchList: {
      23: {
        id: 23,
        user_id: 5,
        ticker_id: 1,
      },
      24: {
        id: 24,
        user_id: 12,
        ticker_id: 2,
      },
    },
    userTransactions: {
      10: {
        id: 10,
        number_shares: 53,
        user_id: 12,
        ticker_id: 1,
        portfolio_id: 10,
      },
      9: {
        id: 9,
        number_shares: 15,
        user_id: 12,
        ticker_id: 2,
        portfolio_id: 11,
      },
      8: {
        id: 8,
        number_shares: 27,
        user_id: 5,
        ticker_id: 3,
        portfolio_id: 11,
      },
    },
    userPortfolio: {
      11: {
        id: 11,
        buying_power: 1208.01,
        total_value: 9702.54,
        user_id: 5,
        ticker_id: 3,
      },
      10: {
        id: 10,
        buying_power: 2800.10,
        total_value: 3290.12,
        user_id: 12,
        ticker_id: 1,
      },
    },
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    email: ["Please enter a valid email"],
    transactionForm: ["Not enough available buying power"],
    tickerSearchForm: ["That is not a valid ticker"],
  },
  session: { currentUserId: 12 }
}
```