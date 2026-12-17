# beebot-deadman
Off-bee dead-man for the Bee Bot watchdog on bee. bee refreshes a secret gist every 5 min; this
hourly GitHub Actions job (public repo, free minutes) fails when the heartbeat is older than 20 min, and GitHub's own
failed-workflow notification reaches the owner. Source of truth: `bee:/home/sasajib/the-data/beebot/watchdog/`.
