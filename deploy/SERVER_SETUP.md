# Server setup (Hetzner VPS)

One-time setup of the production server: the website runs as one Node process behind Caddy (HTTPS), started by
systemd, with a nightly database backup. About an hour the first time. Done for real on 2026-11-30 (Hetzner CPX02,
Helsinki, Ubuntu 24.04); this guide is what actually worked.

Commands marked **laptop** run in WSL on your machine, **root** and **squash** run on the server.
If a step fails, copy the output and ask.

```
internet ──443──> Caddy (HTTPS, certificates) ──> 127.0.0.1:3000 Node: API + website ──> /home/squash/data/squash.db
```

**Before you start, two habits that save a lot of confusion:**
- **Check the prompt before pasting.** `trym@MSI:~/squash-bot$` is the laptop; `root@ubuntu-…#` and `squash@ubuntu-…$`
  are the server. Running a laptop command on the server (or the other way round) is the most common mistake.
- **Paste one command at a time** and wait for it to finish. If one command waits for input (like `ssh`), the lines
  pasted after it get swallowed.

## 1. SSH key (laptop)
You log in to the server with a key instead of a password. The `.pub` line is the public half (safe to share);
`~/.ssh/id_ed25519` without `.pub` is the private half (never share it).
```bash
ls ~/.ssh/id_ed25519.pub || ssh-keygen -t ed25519 -C "trym@squash"   # make one if you don't have one (Enter for defaults)
cat ~/.ssh/id_ed25519.pub                                            # copy this line
```

## 2. Create the server (Hetzner, in the browser)
Type `hetzner.com` yourself (not via an ad). Sign up as a private person (leave "VAT ID" empty); new accounts are
verified (ID or payment method) on `accounts.hetzner.com`.

**Data processing agreement (DPA)**, in the account settings: GDPR wants it, because your users' data lives on
Hetzner's machines. You are the "controller", Hetzner the "processor". Fill in:
- Type of data: Personal master data (names, matches), Communication data (emails), Log data (error log).
- People affected: Clients/customers (the site's users). Organisation: empty for a private person.

**Cloud Console** (`console.hetzner.cloud`, a website, nothing to download): new project, then **Add Server**:

| Field | Choose |
|---|---|
| Location | Helsinki or Falkenstein |
| Image | Ubuntu 24.04 (if 26.04 is offered too, still 24.04: supported until 2029, and this guide is tested on it) |
| Type | The cheapest shared vCPU. 1 GB RAM is enough with the swap file from step 3 (2026: CPX02, about €6/month) |
| Networking | Public IPv4 **on** (sslip.io and Let's Encrypt need it), IPv6 on too |
| SSH key | Paste the line from step 1, name `squash`, and make sure it's **ticked** |
| Backups | **Tick it** (about 20% extra): Hetzner's daily copies are the only backup off this machine |
| Volumes, firewalls, cloud config | Skip (the firewall is `ufw` in step 3) |

When it's running, the **Public IP** (IPv4, four numbers with dots) is `SERVER_IP` below.

## 3. First login and basic security (root)
**laptop:** `ssh root@SERVER_IP`, then answer `yes` to the fingerprint question (asked once; your laptop then
remembers the server). The prompt becomes `root@ubuntu-…#`.
```bash
apt update && apt upgrade -y                       # latest security fixes (purple "restart services" screen: Enter)
fallocate -l 2G /swapfile && chmod 600 /swapfile && mkswap /swapfile && swapon /swapfile   # 2 GB swap: a 1 GB server
echo '/swapfile none swap sw 0 0' >> /etc/fstab    # needs it for npm ci + build during a deploy; keep it after reboots
adduser --disabled-password --gecos "" squash      # the user the app runs as (not root)
ufw allow OpenSSH && ufw allow 80 && ufw allow 443 && ufw --force enable   # firewall: only SSH and web
```
**Key login only.** Hetzner's image left password login switched on, so switch it off explicitly. A file in
`sshd_config.d/` starting with `00-` is read first, and for SSH the first value read wins:
```bash
printf 'PasswordAuthentication no\nKbdInteractiveAuthentication no\n' > /etc/ssh/sshd_config.d/00-keys-only.conf
sshd -t && systemctl reload ssh                    # sshd -t checks the config first, so a typo can't lock you out
sshd -T | grep -iE 'passwordauthentication|kbdinteractiveauthentication'   # both should say "no"
free -h | grep Swap                                # 2.0Gi
systemctl is-enabled unattended-upgrades           # "enabled" (automatic security updates)
```
Before closing this session, check in a **second** terminal that `ssh root@SERVER_IP` still gets you in.
Ignore "New release 26.04 available": don't run `do-release-upgrade` during setup.

## 4. Install Node 24, git and Caddy (root)
```bash
curl -fsSL https://deb.nodesource.com/setup_24.x -o nodesource_setup.sh && bash nodesource_setup.sh
apt install -y nodejs git
node --version && which node                       # v24.x and /usr/bin/node (the systemd files expect this path)

apt install -y debian-keyring debian-archive-keyring apt-transport-https curl
curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/gpg.key' | gpg --dearmor -o /usr/share/keyrings/caddy-stable-archive-keyring.gpg
curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/debian.deb.txt' | tee /etc/apt/sources.list.d/caddy-stable.list
apt update && apt install -y caddy
caddy version
```
If the NodeSource or Caddy commands have changed, use the current ones from
https://github.com/nodesource/distributions and https://caddyserver.com/docs/install.

## 5. Get the code and configure it (squash)
```bash
su - squash                                        # as root no password is asked; prompt becomes squash@…$
git clone https://github.com/TrymBG/SquashBot.git  # first! nano can't save into a folder that doesn't exist
mkdir -p ~/data/backups
nano ~/SquashBot/.env
```
In nano, paste with **Ctrl+Shift+V** (or right-click), save with **Ctrl+O**, **Enter**, exit with **Ctrl+X**:
```
INVITE_CODE=pick-a-code-for-friends
SITE_URL=https://SERVER-IP-WITH-DASHES.sslip.io
NODE_ENV=production
WEB_DIST_PATH=web/dist
DATABASE_PATH=/home/squash/data/squash.db
BACKUP_DIR=/home/squash/data/backups
```
No Discord values: production runs the website only (see "Running the Discord bot too" at the end).
Pick an invite code nobody can guess, with no spaces or quotes (it's compared exactly, case-sensitive).
```bash
chmod 600 ~/SquashBot/.env                         # only the squash user can read it
ls -la ~/SquashBot/.env                            # -rw------- squash squash, size not 0
cut -d= -f1 ~/SquashBot/.env                       # shows only the names, never the values: safe to paste when asking
history -c && history -w                           # in case a secret was typed at the prompt instead of in nano
exit                                               # back to root
```

## 6. Database: start fresh, or move an existing one (laptop)
**Fresh start (what we did):** do nothing. The app creates an empty `squash.db` on its first start, and everyone signs
up on the website.

**Moving an existing database** (e.g. matches recorded with the Discord bot): stop the bot on the laptop first, then
```bash
cd ~/squash-bot
npm run build && npm run backup                    # a consistent snapshot of the database in DATABASE_PATH (laptop .env)
ls backups/                                        # note the newest file name
scp backups/squash-<newest>.db root@SERVER_IP:/home/squash/data/squash.db
ssh root@SERVER_IP chown squash:squash /home/squash/data/squash.db
```
Check what you're moving first: if the laptop's `.env` has `DATABASE_PATH=seed.db`, the backup is the fake seed data.
Discord players can't log in on the website (no "claim your player" yet), so a bot database mostly helps if you
keep running the bot.

## 7. Install the service, the backup timer and the restart permission (root)
```bash
cp /home/squash/SquashBot/deploy/squash.service /home/squash/SquashBot/deploy/squash-backup.service /home/squash/SquashBot/deploy/squash-backup.timer /etc/systemd/system/
grep -E 'Description|ExecStart' /etc/systemd/system/squash.service   # Squash Ladder (website), dist/api.js
echo 'squash ALL=(root) NOPASSWD: /usr/bin/systemctl restart squash' > /etc/sudoers.d/squash   # lets deploy.sh restart the app, nothing else
chmod 440 /etc/sudoers.d/squash && visudo -c        # every file "parsed OK"
systemctl daemon-reload
systemctl enable squash squash-backup.timer
```

## 8. First deploy (squash)
```bash
su - squash
~/SquashBot/deploy/deploy.sh                       # pull, install, test, build, backup, restart, health check (3–6 min)
exit
```
It should end with `==> Deployed: ...`. If not: `journalctl -u squash -n 50`.
("Permission denied"? The file lost its executable flag in git: run `bash ~/SquashBot/deploy/deploy.sh` instead.)

## 9. HTTPS with Caddy (root)
```bash
cp /home/squash/SquashBot/deploy/Caddyfile /etc/caddy/Caddyfile
sed -i 's/squash.example.com/SERVER-IP-WITH-DASHES.sslip.io/' /etc/caddy/Caddyfile   # e.g. 5-222-47-171.sslip.io
grep sslip /etc/caddy/Caddyfile
systemctl reload caddy
sleep 10; journalctl -u caddy -n 30 --no-pager | grep -iE "certificate obtained|error"   # "certificate obtained successfully"
systemctl start squash-backup.timer
systemctl list-timers squash-backup --no-pager     # next run at 04:00
```
Lines saying `"level":"info"` with `no account for configured email` are normal on the first run (Caddy creates its
Let's Encrypt account).

## 10. Check
- **laptop:** `curl https://SERVER-IP-WITH-DASHES.sslip.io/api/health` → `{"ok":true}`, and
  `curl -m 5 http://SERVER_IP:3000/api/health` fails (the firewall keeps port 3000 private).
- Open the site, sign up with `https://…/signup?code=<INVITE_CODE>` (the link fills in the code), register a result.
- After you have a domain: uptime alert at uptimerobot.com, an HTTP(S) monitor for `https://<domain>/api/health`
  every 5 minutes, alert by email. It only knows the URL, no user data.

### Known problem: sslip.io is blocked by Telenor's Nettvern (and other filters)
Free wildcard names like sslip.io are misused for phishing, so DNS filters block the whole domain: Telenor's Nettvern
answers with its own warning server instead of your IP (`getent hosts <name>` shows `nettvern-info.telenor.net`).
This hits anyone whose network runs on Telenor, including some mobile brands, whatever the bill says. Until you have a
domain, per device: the free **1.1.1.1** app by Cloudflare (phones), Firefox's DNS over HTTPS, or a hosts file line
`SERVER_IP SERVER-IP-WITH-DASHES.sslip.io`. **The real fix is your own domain** (see below).

## Deploying a new version by hand
Normally CD does this after a merge (see "Automatic deploys (CD)"). By hand:
```bash
ssh root@SERVER_IP
su - squash -c '~/SquashBot/deploy/deploy.sh'      # quotes: ~ must mean squash's home, not root's
```

## Automatic deploys (CD)
After a PR is merged and CI is green on main, GitHub Actions deploys it: the `deploy` job in `.github/workflows/ci.yml`
connects over SSH and the server runs `deploy.sh`. Its output and ✅/❌ show up in the Actions tab. Manual deploys and
rollbacks (below) still work as before.

Least privilege: a key used only for this, which can only log in as `squash` and only run `deploy.sh`
(a "forced command" in `authorized_keys`: whatever the client asks for, the server runs this command instead). The
server's host key is pinned, so the key is never sent to another machine. One-time setup:

**laptop** (a separate key without a passphrase, since GitHub must use it unattended):
```bash
ssh-keygen -t ed25519 -f ~/.ssh/squash_deploy -N "" -C "github-actions-deploy"
ssh-keyscan -t ed25519 SERVER_IP > ~/squash_known_hosts
ssh-keygen -lf ~/squash_known_hosts                 # must show the fingerprint from your first login, else stop
cat ~/.ssh/squash_deploy.pub                        # copy this line for the server
```
**root** (one line in squash's `authorized_keys`; replace `ssh-ed25519 AAAA… github-actions-deploy` with that line):
```bash
install -d -m 700 -o squash -g squash /home/squash/.ssh
echo 'command="/home/squash/SquashBot/deploy/deploy.sh",no-port-forwarding,no-X11-forwarding,no-agent-forwarding,no-pty ssh-ed25519 AAAA… github-actions-deploy' >> /home/squash/.ssh/authorized_keys
chown squash:squash /home/squash/.ssh/authorized_keys && chmod 600 /home/squash/.ssh/authorized_keys
```
**laptop**, test it (this runs a full deploy, also if you ask for a shell: that's the forced command working):
```bash
ssh -T -i ~/.ssh/squash_deploy squash@SERVER_IP      # ends with ==> Deployed
```
**GitHub** (laptop, in the repo): an environment `production` with three secrets:
```bash
gh api -X PUT repos/TrymBG/SquashBot/environments/production
gh secret set DEPLOY_HOST --env production --body "SERVER_IP"
gh secret set DEPLOY_SSH_KEY --env production < ~/.ssh/squash_deploy
gh secret set DEPLOY_KNOWN_HOSTS --env production < ~/squash_known_hosts
rm ~/squash_known_hosts                             # it's in GitHub now (the private key stays in ~/.ssh as a backup)
```
Turn CD off: delete the `github-actions-deploy` line from `/home/squash/.ssh/authorized_keys` (deploys then fail with
"Permission denied" until you add it back). A new server IP: update `DEPLOY_HOST` and `DEPLOY_KNOWN_HOSTS`.

## Something broke after a deploy: roll back
Go back to the last version that worked (find it with `git log --oneline -5` in `~/SquashBot`, or on GitHub):
```bash
ssh root@SERVER_IP
su - squash -c '~/SquashBot/deploy/deploy.sh 5271ebd'   # the commit that worked
```
This runs the same steps (tests, build, backup, restart) on that commit. Then fix the problem in a new PR; the next
normal `deploy.sh` goes back to the latest main.
- Schema changes are additions only (new tables and columns), so the old code runs fine on the newer database.
- If the data itself got damaged: restore the backup `deploy.sh` made just before the bad version started (the newest
  file in `/home/squash/data/backups`, see "Restore a backup" below).

## Someone forgot their password
There's no email sending, so you make a one-time link and send it to them (works once, for 1 hour):
```bash
ssh root@SERVER_IP
su - squash -c 'cd ~/SquashBot && npm run -s reset-link -- friend@example.com'
```
They open the link, choose a new password, and are logged out on every other device.

## Changing the invite code
```bash
sed -i 's/^INVITE_CODE=.*/INVITE_CODE=new-code/' /home/squash/SquashBot/.env   # as root
systemctl restart squash                          # .env is only read at start
```

## Later: your own domain
Buy it (e.g. Cloudflare Registrar or Porkbun: at-cost prices, free WHOIS privacy; check the renewal price), then:
1. DNS: an **A record** for `@` (and `www` if you like) pointing at `SERVER_IP`. On Cloudflare: **DNS only** (grey
   cloud), not proxied, so Caddy gets its own certificate.
2. Server (root): put the domain in `/etc/caddy/Caddyfile` instead of the sslip.io name, `systemctl reload caddy`.
3. Server: change `SITE_URL` in `.env`, then `systemctl restart squash`.
4. Set up the uptime alert (step 10). Logins are tied to the address, so everyone logs in once more.

## Running the Discord bot too (optional)
Production runs the website only. To run the bot from the same process: add `DISCORD_TOKEN`, `CLIENT_ID` and
`GUILD_ID` to the server's `.env`, change `dist/api.js` to `dist/index.js` in `/etc/systemd/system/squash.service`,
`systemctl daemon-reload && systemctl restart squash`, and stop the bot on your laptop (two bots with one token fight).

## Useful commands
| What | Command |
|---|---|
| App status / logs | `systemctl status squash`, `journalctl -u squash -f` |
| Restart | `systemctl restart squash` |
| Backups | `ls /home/squash/data/backups`, run one now: `systemctl start squash-backup` |
| Restore a backup | `systemctl stop squash`, copy the backup over `/home/squash/data/squash.db` (delete `squash.db-wal`/`-shm`), `chown squash:squash`, `systemctl start squash` |
| Caddy logs | `journalctl -u caddy -n 50` |
