# User Stories

## Users

### Sign Up

- As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  - When I'm on the `/signup` page:
    - I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    - I would like the website to log me in upon successful completion of the sign-up form.
      - So that I can seamlessly access the site's functionality
  - When I enter invalid data on the sign-up form:
    - I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    - So that I can try again without needing to refill forms I entered valid data into.

### Log in

- As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  - When I'm on the `/login` page:
    - I would like to be able to enter my email and password on a clearly laid out form.
    - I would like the website to log me in upon successful completion of the lob-up form.
      - So that I can seamlessly access the site's functionality
  - When I enter invalid data on the log-up form:
    - I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      - So that I can try again without needing to refill forms I entered valid data into.

### Demo User

- As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  - When I'm on either the `/signup` or `/login` pages:
    - I can click on a Demo User button to log me in and allow me access as a normal user.
      - So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

- As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  - While on any page of the site:
    - I can log out of my account and be redirected to a page displaying recent FauxTweets.
      - So that I can easily log out to keep my information secure.

## Robinhood

### Viewing Home Page

- As a logged in user, I want to be able to view all stocks that I own and that are on my watchlists.
  - Clicking "investing" button in the nav bar leads to the home page
  - When I'm on the `/` page:
    - I can see a navbar containing the logo, search bar and investing and account profile dropdown
      - search bar allows me to search a specific stock
    - I can view my portfolio gains and losses, buying power, stocks owned, watchlist stocks.
      - Chart will show the up to date gains/losses for my portfolio along with different time charts to present the data
      - Below the chart, I will see how much buying power I have available
      - To the right I will see each stock that I own, with the ticker, current price, shares, chart and gain/loss
      - Below the stocks I own, I will see all my watchlists containing the stocks I keep track of
- As a logged out user, I will see what the site has to offer with a few links and articles
  - I can log in or sign up if I do not have an account yet

## WatchList (Feature 1)

### Get Watchlist list

- As a logged in user, I want to be able to view list of watchlists by clicking on the name.
  - When I'm on the '/watchlist/:id' page:
    - This page lists all stocks in each watchlist
    - Clicking the name of the list allows you to change the name
    - There will be a "..." button when clicked:
      - pops up modal to delete a list
      - save button

### Create a watchlist

- As a logged in user, I want to be able to create a new watch list.
  - When I'm on the `/` page:
    - I can click "+" button next to Lists and a small form will show:
      - Form asks for watchlist name (required field)
      - Cancel Button
      - Create List Button
    - Created list shows up on top
    - clicking on the arrow next to name expands the list showing each stock
    - clicking on the list name will link to '/watchlist/:id' showing the list of all stocks and other lists

### Update watchlist

- As a logged in user, I want to be able to update the watchlist name and add stocks to it.
  - When I'm on the `/` page:
    - There will be a "..." button when clicked:
      - pops up modal to change the watchlist name
      - save button
  - When I'm on the '/' or '/watchlist/:id':
    - I can click on any stock in the list and be lead to the single stock detail page '/stocks/:ticker'
    - I can update a watchlist by going to a single stock page and clicking "+ Add to Lists" button
      - Modal pops up showing checkboxes to add to specific list(s)
      - Modal allows me to create a new list as well
      - clicking save changes will allow me to save any changes

### Delete watchlist

- As a logged in user, I want to be able to delete a watchlist name or delete stocks from specific list(s).
  - When I'm on the `/` or '/watchlist/:id' page:
    - There will be a "..." button when clicked:
      - pops up modal to confirm delete of watchlist
  - When I'm on the '/':
    - I can click on any stock in the list and be lead to the single stock detail page '/stocks/:ticker'
    - I can delete a stock from a watchlist by going to a single stock page and clicking "Add to Lists" button
      - Modal pops up showing checkboxes to add to specific list(s)
      - clicking save changes will allow me to save any changes
  - When I'm on the '/watchlist/:id' page:
    - I can click the "x" button to remove a stock from the watchlist

### Viewing Single Stock Details

- As a logged in user, I want to be able to search or click on a stock ticker in my watchlist and be led to a single stock page.
  - When I'm on the `/stocks/:ticker` page:
    - I can view the stock name, current price, gain/loss, graph with option to use different time chart
    - below the chart shows:
    - If stock is not owned:
      - today's volume
      - About the stock showing: description, CEO, Employees, Headquarters, Founded
      - Key statistics showing: market cap, p-e ratio, average volume, dividend yield, high, low, volume, open price, 52 
        week high, 52 week low
      - History showing: list of past transactions for specific stock
    - If stock is owned:
      - Shows all the above in addition to the below
      - shows market value with today's return and total return
      - shows average cost with number of shares and portfolio diversity

## Portfolio (Feature 2)

### View Portfolio

- As a logged in user, I want to be able to view my portfolio if I own stocks.
 - When I'm on the `/` page:
   - I can see all stocks I own
   - How many shares of each stock
   - current price of each stock and gain/loss

### Create/Update a Portfolio by Buying/Selling a Stock

- As a logged in user, I want to be able to buy/sell a stock.
  - When I'm on the `/stocks/:ticker` page:
    - There will be a form to the right asking for the below:
      - If stock not owned: 
        - Buy <ticker>
        - Buy in shares
        - Shares input field
        - Market price
        - Total cost
        - "Review order" button when clicked will ask you to confirm order
        - Buying power available
      - If stock owned:
        - option to buy or sell the stock
        - selling a stock has the same fields but instead of buying power it shows number of shares
    - If anything other than number is entered it will default to 0

### Deleting a stock from portfolio
- As a logged in user, I want to be able to delete a stock from my portfolio by selling all shares that I own.
  - When I'm on the `/stocks/:ticker` page:
      - selling a stock has the same fields but instead of buying power it shows number of shares
      - selling all shares will remove the stock from a users portfolio

## Payment method (feature 3)

### Viewing Payment methods

- As a logged in user, I want to be able to add buying power to my account by clicking on buying power then deposit funds
  - When I'm on the `/transfers` page:
    - I can click on buying power and a drop down will show a "deposit funds" button
      - Clicking deposit fund will pop up a modal showing:
        - Amount to deposit
        - Confirm deposit button

### Add Payment method
- As a logged in user, I want to be able to add a banking account to make deposits
  - When I'm on the `/transfers` page:
    - Button that allows me to add a banking account:
      - Bank name
      - Routing number
      - Account number

### Update Payment Method
- As a logged in user, I want to be able to update a banking account


### Delete Payment Method
- As a logged in user, I want to be able to Delete a banking account

## Recurring Investment (feature 4)

### Viewing all recurring investments
- As a logged in user, I want to be view all recurring investments
  - When I'm on the `/recurring` page:
     - There will be a button that will pop up a modal
     - There will be a list of all recurring investments

### Creating a recurring investment

- As a logged in user, I want to set up a recurring investment
  - When I'm on the `/recurring` page:
     - There will be a button that will pop up a modal and input fields:
        - Stock
        - shares
        - frequency (weekly or monthly)
        - payment info

### Updating a recurring investment

- As a logged in user, I want to be able to update a recurring investment
  - When I'm on the `/recurring` page:
     - There will be a button that will pop up a modal and allow me to update:
        - shares
        - frequency (weekly or monthly)
        - payment info

### Deleting a recurring investment

- As a logged in user, I want to be able to cancel a recurring investment
  - When I'm on the `/recurring` page:
     - There will be a cancel button that will pop up a modal asking me to confirm cancellation

### View historical data (bonus)

- As a logged in user, I want to be able to click the "Account" dropdown and click "transfers" or "history".
  - When I'm on the `/account/transfers` page:
    - I can view all deposits I have made
  - When I'm on the `/account/history` page:
    - I can view all stock transactions


