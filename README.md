# 789 Partners

Our shared workspace for client work and company notes. Run by Francois and Gerhard.

## Layout

```
hq/                     the business itself
  meetings/             our partner meetings (YYYY-MM-DD-topic.md)
  playbooks/            how we run engagements, proposals, pricing
  templates/            reusable meeting and proposal templates
  pipeline.md           prospects and leads
clients/
  _template/            copy this folder to start a new client
  <client-name>/        one folder per client
```

## Adding a new client

1. Copy `clients/_template/` and rename the copy to the client's name, in lowercase with dashes, e.g. `clients/acme-corp/`.
2. Fill in its `README.md`.
3. Add a line to the client list below.

## Clients

| Client | Lead | Status | Folder |
|---|---|---|---|
| Pontive | Francois | Active | [clients/pontive](clients/pontive) |
| Uncapt | Gerhard | Active | [clients/uncapt](clients/uncapt) |
| Reo Gro | Gerhard | Active | [clients/reo-gro](clients/reo-gro) |

## House rules

- **Notes go here, big files don't.** Decks, videos and designs live in Google Drive or Dropbox; link to them from the client's README. GitHub blocks files over 100 MB.
- **No secrets.** No passwords, API keys or signed contracts. Use a password manager and Drive.
- **Date first:** name notes `YYYY-MM-DD-topic.md` so they sort in order.
- **Tasks** go in GitHub Issues, labelled with the client's name.

## Moving to one repository per client later

Each client folder is self-contained. To give a client its own repository, create one and move that folder's contents into it.
