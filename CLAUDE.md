# self_healing_network

Small Flask prototype for network checks: ping and DNS results served as a web page and JSON. Public repo, last active 2023. Python.

Part of Rory's hub: general rules are in `C:/Users/Rory/projects/github/_assistant/CLAUDE.md`.

## Run

- `pip install flask`, then `python app.py`.
- Routes: `/` (page from `templates/nethome.html`), `/get_ping_results`, `/check_dns`.

## Layout

- `app.py`: Flask routes
- `scripts/check_ping.py`, `scripts/check_dns.py`: the checks; `scripts/inventory.json`: hosts to check
- `templates/`, `static/`: front end

## Gotchas

- The repo is public. Do not put real hostnames, IPs, credentials, or work inventory data into `inventory.json` or anywhere else.
- No tests exist yet.
