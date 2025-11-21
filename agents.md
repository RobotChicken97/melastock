# Agents Playbook

Minimal steps for automation scripts or operators.

- Always run commands from `/Users/obot/Documents/melastock/melastock`.
- Start dependencies first: `brew services start mariadb@10.6 redis`.
- If apps are missing (fresh clone), pull them:  
  `bench get-app --branch version-15 https://github.com/frappe/frappe`  
  `bench get-app --branch version-15 https://github.com/frappe/erpnext`  
  `bench get-app --branch version-15 https://github.com/frappe/hrms`
- Ensure default site: `bench use melastock` (idempotent, creates `sites/currentsite.txt`).
- Bring stack up: `bench start` (keep foreground). Stop with Ctrl+C.
- Health check: `curl -I http://melastock.localhost:8000` should return 200 and `X-Page-Name: login`.
- Credentials: `Administrator` / `admin` (change via `bench --site melastock set-admin-password ...`).
- Logs for diagnosis: `/tmp/melastock-bench.log` if started via background, or `logs/worker*.log` for workers.
- Do not run `bench update` or `bench setup production` without explicit approval; this bench is for local dev.
- For scripting, prefer `bench --site melastock execute ...` instead of touching DB directly.
- After changes, record concise, non-environment-specific key learnings in the relevant `.md` docs; keep them brief and rotate/prune so the files stay small and useful.
