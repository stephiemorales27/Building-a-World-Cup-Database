# Building a World Cup Database

## Overview

This project shows how I turn raw data into a structured database and extract insights from it. I loaded World Cup match results from a CSV file into a PostgreSQL database using a Bash script, then wrote SQL queries that answer questions such as how many goals were scored, who won each tournament and which teams reached a given round.

**Skills demonstrated:** relational database design, Bash scripting, loading data from CSV files, SQL queries with joins and aggregate functions, and automation.

It is part of the freeCodeCamp Relational Databases certification.

## Files

- `insert_data.sh`: Bash script that reads `games.csv` and fills the database.
- `queries.sh`: Bash script that runs SQL queries and prints the results.
- `games.csv`: source data with the World Cup matches.
- `expected_output.txt`: expected result of `queries.sh`, used to check the queries.
- `worldcup.sql`: database dump that recreates the `worldcup` database.

## Database Structure

The `worldcup` database has two related tables:

- `teams`: each team appears once (24 teams), with a unique `name`.
- `games`: each match (32 games) with its year, round, winner, opponent and goals. `winner_id` and `opponent_id` are foreign keys that point to `teams`.

All columns use the `NOT NULL` constraint to keep the data complete.

## How It Works

1. `insert_data.sh` reads `games.csv` line by line.
2. Each team is inserted only if it does not exist yet, so there are no duplicates.
3. The team IDs are looked up from the database instead of being typed by hand.
4. Each match is saved with the correct IDs for the winner and the opponent.
5. `queries.sh` runs the queries and prints answers such as total goals, averages, tournament champions and more.

## How to Run

1. Make the scripts executable:
   ```bash
   chmod +x insert_data.sh queries.sh
   ```
2. Load the data:
   ```bash
   ./insert_data.sh
   ```
3. Run the queries:
   ```bash
   ./queries.sh
   ```

## Example Queries

- Total and average goals scored by winning teams
- Most goals scored in a single game
- Winner of the 2018 tournament
- Teams that played in the 2014 round of 16
- Year and name of every champion

## Skills and Tools

- **SQL / PostgreSQL:** joins, `UNION`, `GROUP BY`, aggregate functions (`SUM`, `AVG`, `MAX`, `COUNT`)
- **Bash scripting:** reading CSV files, conditions and automation
- **Database design:** primary keys, foreign keys and constraints

## Notes

This project was completed as part of the freeCodeCamp Relational Databases curriculum. It contains no credentials or personal data.
