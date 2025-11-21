# Melastock (Frappe + ERPNext + HRMS)

Local bench ready to run Frappe 15 with ERPNext 15 and HRMS 15 on macOS. Apps are not vendored; fetch them with `bench get-app` as shown below. Site `melastock` is already present locally.

## Stack
- Frappe 15.89.0 / ERPNext 15.89.1 / HRMS 15.52.3
- Bench 5.27.0, Python 3.13.9 (env/), Node 22.20.0, Yarn 1.22.x
- MariaDB 10.6 (Homebrew), Redis 8.4 (Homebrew)

## Quick start (after cloning)
1) Start databases
```bash
brew services start mariadb@10.6
brew services start redis
```
2) Pull upstream apps (pinned to version-15)
```bash
bench get-app --branch version-15 https://github.com/frappe/frappe
bench get-app --branch version-15 https://github.com/frappe/erpnext
bench get-app --branch version-15 https://github.com/frappe/hrms
```

3) Copy config template
```bash
cp sites/common_site_config.example.json sites/common_site_config.json
```

4) Create the site if it isn't already present
```bash
bench new-site melastock --admin-password admin
```

5) Set default site (idempotent)
```bash
cd /Users/obot/Documents/melastock/melastock
bench use melastock  # writes sites/currentsite.txt
```
6) Run the stack
```bash
bench start
```
7) Visit http://melastock.localhost:8000 and log in as `Administrator` / `admin`.

Stop with Ctrl+C in the bench terminal. Optional: `brew services stop mariadb@10.6 redis`.

## Ports
- Web: 8000
- SocketIO: 9000
- Redis queue: 11000
- Redis cache (also used by socketio): 13000

## Common tasks
- Reset admin password: `bench --site melastock set-admin-password <new>`
- List installed apps: `bench --site melastock list-apps`
- Clear cache / rebuild assets: `bench --site melastock clear-cache` then `bench build`
- Backup: `bench --site melastock backup`

## Troubleshooting
- 404 after starting: ensure `sites/currentsite.txt` contains `melastock` (run `bench use melastock`).
- MySQL password prompts: Homebrew MariaDB is passwordless locally; connect with `mysql -u root`. The site DB password is stored in `sites/melastock/site_config.json` and managed by bench.
- Yarn error about `thehutgroup.pem`: unset `NODE_EXTRA_CA_CERTS` or point it at a real certificate.
- Need a clean restart: stop any running bench (`pkill -f 'honcho|bench serve'`), then repeat Quick start.

## Layout
- `apps/` Frappe, ERPNext, HRMS sources
- `sites/melastock/` site data and `site_config.json`
- `sites/common_site_config.json` bench settings
- `config/redis_*.conf`, `Procfile`
- `logs/` runtime logs (worker logs are redirected there)
