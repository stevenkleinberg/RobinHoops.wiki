# MVP: Minimum to Pass

## Users

-   A new user can sign up for an account
-   An existing user can log in
-   A demo user can try out the site without an account

## Player Shares (CRUD)

-   Users can Buy shares , view shares , sell shares , and sell all shares in a Player.
-  Player Shares  will belong to the user
- Player Shares  values will be controlled by the Points Per Game by the player at the current point in time
-
## Team Shares CRUD)

-  Users can Buy shares , view shares, sell shares , and sell all shares in a Team.
-  Team Shares will belong to the User.
-  Teams values will be controlled by the Wins/Loss ratio of the team at the current point in time.

## Players 

- Players will be a Table of all NBA players and their points per game and value
- Players will not be created or destroyed
- Players will be updated nightly VIA  the [NBA-API](https://rapidapi.com/api-sports/api/api-nba).
- Players will be readable on a player stock page, where users can see their history and purchase Player shares

##  Teams 

- Teams will be a table of all NBA teams and their current win/loss ratio and value
- Teams Will not be created or destroyed
- Teams will be updated nightly with the current data via  the [NBA-API](https://rapidapi.com/api-sports/api/api-nba).
- Teams will be readable on a Team stock page where users can see their history and purchase Team shares


## Cash (CRUD)

- Users can deposit, spend, earn, and withdraw cash from their Wallet

# Four Full Features

## Live Updated Player Values
I would like to have the players values and stats be able to be updated Live during games through the [NBA-API](https://rapidapi.com/api-sports/api/api-nba).
	- C: Live stats and values would be created when a player begins a game
	- R: Live stats and values would be shown on the individual Player page.
	- U: Live stats would be updated Periodically During the length of the players game.
	- D: Live stats would be deleted when the players game has ended.

## Live Updated Team Values
I would like to have the Teams values and scores be able to be updated Live during games through the [NBA-API](https://rapidapi.com/api-sports/api/api-nba).
	- C: Live Scores and values would be created when a Team begins a game
	- R: Live Scores and values would be shown on the individual Team page.
	- U: Live Scores would be updated Periodically During the length of the Game.
	- D: Live Scores would be deleted when the players game has ended. 

# Bonus Features

## Trending Stocks

-   A list of Teams and Players unowned by the User that are  trending and designated good picks.

## Leagues

-   A group of users  will be able to form a league, where all players would begin the season with a set amount of cash and the winner will be ranked on growth of value. 