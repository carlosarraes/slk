# slk

Read-only Slack CLI for agents, written in Rust. It can list, read and search; it has no command that posts, edits or reacts, and the HTTP client refuses any Slack method that isn't on a read-only allowlist.

## Install

```sh
curl -sSf https://raw.githubusercontent.com/carlosarraes/slk/main/install.sh | sh
```

## Auth

```sh
SLK_LOGIN_TOKEN=xoxp-... slk auth login      # user token (search works) or xoxb bot token
slk auth parse-curl --login < request.curl   # browser session: DevTools → Network → any /api/ call → Copy as cURL
```

Credentials are stored in `~/.config/slk/workspaces.json` (mode 0600). `slk auth list` and `slk auth set-default` manage several workspaces. For one-off use, `SLK_TOKEN=xoxp-... slk ...` stores nothing.

## Use

```sh
slk conversations read '#general' --limit 20
slk conversations read https://acme.slack.com/archives/C123/p1700000000123456   # opens the thread
slk search messages "deploy failed" --in '#ops' --from '@ana'
slk conversations unread --messages
slk users info ana@acme.com
```

Output is JSON when stdout isn't a terminal; `--fields ts,author,text` cuts it down. `slk llm` prints the agent guide.
