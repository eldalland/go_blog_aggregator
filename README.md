# Gator

A command-line RSS feed aggregator written in Go. Follow feeds, collect their posts in PostgreSQL, and browse them from your terminal.

## Tech stack

- Go 1.25
- PostgreSQL
- [sqlc](https://sqlc.dev) for type-safe queries
- [Goose](https://github.com/pressly/goose) for migrations

## Setup

You need Go, PostgreSQL, and Goose installed.

1. Clone and build:

   ```bash
   git clone https://github.com/eldalland/go_blog_aggregator.git
   cd go_blog_aggregator
   go build -o gator .
   ```

2. Create a database and run the migrations:

   ```bash
   createdb gator
   goose -dir sql/schema postgres "postgres://username:@localhost:5432/gator?sslmode=disable" up
   ```

3. Create `~/.gatorconfig.json` with your connection string:

   ```json
   {
     "db_url": "postgres://username:@localhost:5432/gator?sslmode=disable",
     "current_user_name": ""
   }
   ```

## Usage

```bash
./gator register erik
./gator addfeed bootdev https://blog.boot.dev/index.xml
./gator agg 1m        # fetch a feed every minute; Ctrl+C to stop
./gator browse 5
```

| Command | Description |
| --- | --- |
| `register <name>` | Create a user and log in as them |
| `login <name>` | Switch to an existing user |
| `users` | List users and show who is logged in |
| `addfeed <name> <url>` | Add a feed and follow it |
| `feeds` | List all feeds and who added them |
| `follow <url>` | Follow an existing feed |
| `following` | List the feeds you follow |
| `unfollow <url>` | Unfollow a feed |
| `agg <interval>` | Fetch posts continuously, such as every `30s` or `5m` |
| `browse [limit]` | Show posts from feeds you follow (default 2) |
| `reset` | Delete all data and recreate the tables |
