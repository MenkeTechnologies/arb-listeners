# listeners

A live TUI dashboard of the machine's listening TCP sockets. It re-runs `lsof`
every 5 seconds and renders the open listening file descriptors, so it needs
nothing piped in.

## Concept

```
! { lsof -iTCP -sTCP:LISTEN -P -n } every 5s
```

- `-iTCP -sTCP:LISTEN` — only TCP sockets in the LISTEN state.
- `-P` — numeric ports (no `/etc/services` name lookup).
- `-n` — numeric host addresses (no reverse DNS).

Works on macOS and Linux (both ship `lsof`).

## Widgets

- **total** — count of listening file descriptors.
- **socks** — a table, one row per listening socket, with columns
  `COMMAND / PID / USER / TYPE / ADDRESS`. `ADDRESS` is the bound `addr:port`
  (e.g. `*:22`, `127.0.0.1:6986`, `[::1]:6986`). The `lsof` header row is
  dropped with `reject /^COMMAND/`.
- **bycmd** — a bar chart of listener count grouped by process command
  (`field 1 | tally`), busiest first, top 15.

## Run

```sh
arb listeners.arb
```

Add it as a package and launch by name:

```sh
arb add listeners
arb listeners.arb
```

## sudo

`lsof` only reports sockets whose owning process you can see. Without root you
get your own processes plus anything world-visible. To enumerate **every**
listening socket on the host (including other users' and system daemons'), run
with elevated privileges:

```sh
sudo arb listeners.arb
```

## Web target

Render the same spec as a served browser dashboard:

```sh
arb --serve --port 8080 listeners.arb
```
