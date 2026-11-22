# DEPLOY

How EVLOS runs on the Google Cloud VM, written from what was actually done on 8 and 9 Nov 2026. Everything here is a command you can copy. For local development use `docs/SETUP.md`. To run another project on the same VM, read `docs/VM_MULTI_PROJECT.md` first.

## 1. What runs where

```
Rector's browser ── https://evlos.34-55-12-141.sslip.io ──┐
Device ───────────── http://34.55.12.141:8081 ─────────────┤
                                                           ▼
                         VM evlos-server (34.55.12.141)
   ┌─ edge Caddy (ports 80, 443): HTTPS certificate, sends each name to a project
   │        ├─ /api/public...  → evlos-api :3001   (Public Live View, no login)
   │        ├─ /api/...        → evlos-api :3000   (Rector's page API, login)
   │        └─ everything else → evlos-web :80     (the built page files)
   ├─ evlos-api    the server: Device on 8081, page API, Public Live View, the schedule loop
   ├─ evlos-web    the built page, served as plain files
   └─ evlos-postgres-1   PostgreSQL 16, data in the Docker volume `evlos_evlos-db`
```

Only ports 80, 443 and 8081 are open to the internet. The page API (3000), the Public Live View (3001) and PostgreSQL are reachable only inside Docker.

| Part | Choice | Why |
|------|--------|-----|
| Address | `evlos.34-55-12-141.sslip.io` | Caddy can only get a free HTTPS certificate for a name, not for a bare IP. sslip.io turns any name that contains the IP into that IP and needs no sign-up. DuckDNS was considered and not used. A Vercel rewrite that fetches the pages from the VM was also not used, because its last hop would be unencrypted; a Vercel redirect to the HTTPS name is used for a short address (section 10). |
| Images | Built on the VM with `docker compose build` | A first deployment needs no registry. If a build is ever killed for lack of memory, build on the PC or in GitHub Actions instead. |
| Updates | By hand (section 8) | One small VM and one author; a deploy pipeline was cut from Phase 6. |
| Versions | Node 22.23.4, PostgreSQL 16.15, Caddy 2.11.9 | Pinned exactly in `Dockerfile` and both `docker-compose.yml` files. |

## 2. The Google Cloud VM (Always Free)

The aim is to pay nothing. These settings keep the VM inside the Always Free limits:

| Setting | Value |
|---------|-------|
| Project | `evlos` (the default "My First Project", renamed) |
| Region and zone | `us-central1`, `us-central1-a` (only `us-west1`, `us-central1` and `us-east1` are free) |
| Machine | E2, `e2-micro` (2 vCPU shared, 1 GB), provisioning model Standard (not Spot) |
| Boot disk | Ubuntu 24.04 LTS x86/64, **Standard persistent disk**, 30 GB (not Balanced, not SSD) |
| Backups, snapshots | Off. A snapshot schedule is not free and the console attaches one by default: remove it. |
| Ops Agent | Not installed (it uses memory and sends logs that can be billed) |
| Firewall | HTTP and HTTPS ticked at creation, plus the rule `evlos-device`: ingress, TCP 8081, tag `http-server` |
| IP address | The VM's external IP promoted to static (`evlos-ip`, 34.55.12.141) and kept attached; an unattached static IP is billed |

Notes:
- The console's "Monthly estimate" shows the full price (about $6 a month) because it does not subtract the Always Free allowance. The real check is Billing, Reports a day or two later, which should show 0.
- Traffic from the VM to India is not covered by the free 1 GB a month (that covers North America). EVLOS sends very little, so expect paise at most.
- A budget of ₹10 a month with alerts at 50%, 90%, 100% and 150% is set under Billing, Budgets and alerts.
- India asks for a ₹1,000 prepayment before a free trial. It is credited to the account.

## 3. Prepare the VM

Connect with the **SSH** button in Compute Engine, VM instances. Then:

**Swap (2 GB), so a memory spike slows the VM instead of killing a program**

```
sudo fallocate -l 2G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
echo 'vm.swappiness=10' | sudo tee /etc/sysctl.d/99-swappiness.conf
sudo sysctl --system
free -m
```

`free -m` must show about 2047 in the Swap row, and still does after a reboot.

**Docker and Compose, from Docker's own package source**

```
sudo apt-get update
sudo apt-get install -y ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo $VERSION_CODENAME) stable" | sudo tee /etc/apt/sources.list.d/docker.list
sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-compose-plugin
sudo usermod -aG docker $USER
```

Type the `echo "deb ..."` line in full. A shortened `[...]` is written into the file as it is and `apt` then refuses to read it. Close the SSH window and open it again, so `docker ps` works without `sudo`. Check with `docker --version`, `docker compose version` and `docker run --rm hello-world`.

**The code**

```
sudo apt-get install -y git
git clone https://github.com/dhrumil92/EVLOS.git
```

## 4. Settings

```
cd ~/EVLOS/deploy
cp .env.example .env
chmod 600 .env
openssl rand -hex 16
nano .env
```

Put the random string in `POSTGRES_PASSWORD` (letters and digits only; Compose would read a `$`). Fill in `SMTP_USER`, `SMTP_PASSWORD` (the 16-character Google app password, no spaces) and `EMAIL_FROM`. Use the same Gmail address in `EMAIL_FROM` as in `SMTP_USER`: Gmail replaces any other sender address with the account that logged in. Leave `PUBLIC_URL=https://evlos.34-55-12-141.sslip.io`. `.env` is never committed, and its contents must never be pasted into a chat or an issue.

## 5. Start

**The front Caddy first.** It creates the shared network `edge`.

```
cd ~/EVLOS/deploy/edge
docker compose up -d
```

**Build the images** (about 10 minutes on this VM; the first `api` build can take longer)

```
cd ~/EVLOS/deploy
docker compose build api
docker compose build web
```

**The database, the tables and the Rector**

```
docker compose up -d postgres
docker compose ps
docker compose run --rm api node apps/api/dist/db/migrate-cli.js
docker compose run --rm api node apps/api/dist/create-rector.js the.rector@example.com
```

Wait for `postgres` to show `(healthy)` before the migration. The Rector's password is typed twice at a hidden prompt and needs at least 12 characters.

**Everything**

```
docker compose up -d
docker compose ps
docker compose logs --tail 30 api
```

Open `https://evlos.34-55-12-141.sslip.io`: the login page appears with the padlock. `/live` (the Public Live View) loads without a login.

**More Rector logins, and a forgotten password.** The same two scripts as on the PC (`npm run rector:create` and `npm run rector:password`), run inside the container. Each asks for the password at a hidden prompt, needs at least 12 characters, and never writes it to `.env` or the shell history.

```
cd ~/EVLOS/deploy
docker compose run --rm api node apps/api/dist/create-rector.js another.rector@example.com
docker compose run --rm api node apps/api/dist/set-rector-password.js the.rector@example.com
```

The first adds a login for another Rector. The second sets a new password for a Rector who is locked out and cannot use the emailed reset link (which needs `PUBLIC_URL` and the Gmail settings in `deploy/.env`); it ends every login of that Rector and closes any open reset link.

## 6. The Device

1. Register its serial number (from the Device's System Info). EVLOS refuses uploads from any other serial.

   ```
   docker compose exec postgres psql -U evlos -d evlos -c "INSERT INTO devices (device_serial, label) VALUES ('YOUR-DEVICE-SERIAL', 'Pooja Device');"
   ```

2. On the Device, set the Cloud server (ADMS) address to `34.55.12.141` and the port to `8081`. The Device needs internet access now, because the server is no longer on the hostel network. A hostel router that blocks outgoing connections to port 8081 would stop it.
3. Within a minute the Rector's page shows the Device as seen (Last Seen).

**Done on 16 Nov:** the author's Device was set to `34.55.12.141` and port `8081`, a real Punch appeared on the Rector's live view at once, and the Device was then mounted at the Pooja location.

**Copying the users onto the Pooja Device (17 to 20 Nov).** A finger is recognised only by a Device that holds that user. The hostel enrols Students on its other Devices, so the Pooja Device did not know most of them. EVLOS never stores fingerprints, so the users are copied between Devices by USB, never through EVLOS:
1. On the pen drive (FAT32), make an empty folder named `md5`. Without it the Device did not offer its USB menu (its `log.txt` said `/mnt/removable/md5 not found`).
2. On the mess Device: USB Manager, Download, User Data.
3. On the Pooja Device: USB Manager, Upload, User Data. The users there are replaced; the Device's own settings, including the server address, stay.
4. Punch with a few Students and check that the live view shows the right names (the Device user ID is the Student ID).
5. Wipe the pen drive: the files hold fingerprint templates. Never put them in this repository or a chatbot.

Pointing the Pooja Device at the hostel's own Device software (easyWDMS on the hostel network) for a while did not copy the users, so the USB copy is the way for now. A Student enrolled later must be copied again the same way.

**When the Device loses the server.** The Device keeps every Punch and uploads it when it is back, so nothing is lost (checked on 20 Nov). It showed Wi-Fi "connected" with no server, and after a restart "searching for IP"; both times the hostel Wi-Fi itself was down. If it keeps happening while other devices are online, ask the person in charge of the hostel network to reserve an address for the Device on the router (by its MAC address), and keep DHCP on in the Device. Never pick a fixed address yourself: one already in use stops both devices.

**Testing without the Device** (run on a PC, in PowerShell; it checks the firewall, the port and the registration)

```
curl.exe "http://34.55.12.141:8081/iclock/cdata?SN=YOUR-DEVICE-SERIAL"
curl.exe -i "http://34.55.12.141:8081/iclock/cdata?SN=WRONG123"
curl.exe -X POST "http://34.55.12.141:8081/iclock/cdata?SN=YOUR-DEVICE-SERIAL&table=ATTLOG" --data-binary "TEST0001`t2026-11-08 06:00:00`t0`t1"
```

The first prints the Device options, the second `403 Forbidden`, the third `OK: 1`. The stored Punch for 06:00 IST read back as `00:30:00+00` in PostgreSQL, so the IST conversion is right. Then remove the test data:

```
docker compose exec postgres psql -U evlos -d evlos -c "DELETE FROM punches WHERE student_id = 'TEST0001';"
docker compose exec postgres psql -U evlos -d evlos -c "UPDATE devices SET last_seen_at = NULL WHERE device_serial = 'YOUR-DEVICE-SERIAL';"
```

## 7. The Students

The container has no CSV file on purpose (`.dockerignore` blocks `*.csv`), so pass the Rector's file in from the host. Check first without `--save`, then save.

```
chmod 644 ~/roster.csv
docker compose run --rm -v ~/roster.csv:/tmp/roster.csv api node apps/api/dist/load-students.js /tmp/roster.csv
docker compose run --rm -v ~/roster.csv:/tmp/roster.csv api node apps/api/dist/load-students.js /tmp/roster.csv --save
rm ~/roster.csv
```

Real Student data never goes into the repository, and real emails to Students start only after the Rector agrees in writing.

**What the Rector's file needed (16 Nov).**
- The loader reads columns by their title, in any order, and ignores the others. The titles must be `Student ID`, `Name`, `Room` and `Email` (`Phone` is optional). The Rector's file had `Device Enrollment ID`, `FULL NAME`, `Room NO.`, `Student Email Address` and `SR.`, so a copy was made with the titles renamed and `SR.` removed.
- The first checks found 3 repeated Student IDs, which the Rector corrected. A Student ID is used once and never reused, so a repeat stops the whole load.
- The save is all or nothing, and an ID already in the database is refused. The 5 Students already added for testing under their real IDs were therefore removed from the file, and the other 349 were saved. Check the file on the PC first (`npm run students:load -- roster.csv`, never with `--save`), but the check that counts is the one on the VM, because the PC's database holds other test Students.
- Students are Active from the Day they are loaded, with no Punch for that Day. Load them before the Pooja Window opens, or leave that Day unfinalized: finalizing it would make every Student with no Punch Absent.
- Afterwards delete the CSV on the VM and on the PC, and Deactivate any test Student who is not on the list.

## 8. Updating the VM

```
cd ~/EVLOS
git pull
cd deploy
docker compose up -d --build
docker compose run --rm api node apps/api/dist/db/migrate-cli.js
```

Run the migration only when the update added one (`apps/api/migrations`); it skips those already applied. A rebuild restarts the API, so do it when no Day is being finalized.

## 9. After a restart

All four containers carry `restart: unless-stopped`, and Docker starts with the VM. Stopping and starting the VM from the console on 9 Nov brought the edge Caddy, the API, the web page and PostgreSQL back with no manual step, with the same static IP and the swap file in place.

## 10. The short address

`evlos.vercel.app` is easier to remember than `evlos.34-55-12-141.sslip.io`, so a redirect page on Vercel forwards to it:

| Open | Goes to |
|------|---------|
| `evlos.vercel.app` | `https://evlos.34-55-12-141.sslip.io/` (the Rector's page) |
| `evlos.vercel.app/live` | `https://evlos.34-55-12-141.sslip.io/live` (the Public Live View) |

- It is a separate repository, `evlos-redirect` (two files: `index.html` and `vercel.json`), imported into a Vercel project named `evlos`. It is not part of this repository.
- It is a browser redirect, so nothing from EVLOS passes through Vercel: the login and every page are served by the VM over HTTPS. If Vercel were down, the sslip.io address would still work.
- sslip.io is still needed. Caddy gets its HTTPS certificate for that name, and the redirect only points to it.
- Vercel Web Analytics (switched on in the Vercel project, Analytics) counts visits to the short address: visitors, page views, countries and devices. It cannot see what happens on the VM after the redirect.
- If the VM's IP ever changes, change the `destination` line in `index.html` and the name in `deploy/edge/Caddyfile` and `deploy/.env` (`PUBLIC_URL`).
- `PUBLIC_URL`, and so the link in a password reset email, stays on the sslip.io address: the short one would only add a redirect.
- The Rector should bookmark the short address. A bookmark of the long one skips Vercel and is not counted.

## 11. Checking and troubleshooting

| What | Command or place |
|------|------------------|
| Are the containers up? | `docker ps` |
| Memory | `free -m` (about 470 MB available with EVLOS running) and `docker stats --no-stream` |
| The API's log | `cd ~/EVLOS/deploy && docker compose logs --tail 50 api` |
| The front Caddy's log | `cd ~/EVLOS/deploy/edge && docker compose logs --tail 50 caddy` |
| Is it serving? | `https://evlos.34-55-12-141.sslip.io/api/public/live` answers with numbers, no login. It reads the database, so it also shows that Caddy, the API and PostgreSQL work. It is the address the uptime monitor watches (section 12). |
| Uptime monitor | UptimeRobot (free plan), dashboard.uptimerobot.com: it checks the address above every 5 minutes and emails the author when it fails. It shows Up or Down, the uptime percentage and a log of outages. |
| Cost | Billing, Reports; the ₹10 budget alert emails on any charge |

| Symptom | Cause |
|---------|-------|
| 502 in the Caddy log, `lookup evlos-web` or `evlos-api` | That container is not running, or the edge network is missing. Start the edge Caddy first, then `docker compose up -d`. |
| `network edge declared as external, but could not be found` | The edge Compose project was never started. |
| Build says `Killed` or exit 137 | Out of memory. Build one image at a time, and check swap with `free -m`. |
| `permission denied` on `docker ps` | The `docker` group needs a new login. Close and reopen SSH. |
| The page loads but login fails with no error | `COOKIE_SECURE=true` needs the HTTPS address; open the page by the `https://` name, not by the IP. |
| Bots ask for `/.env`, `/wp-config.php`, `/.git/HEAD` | Every public IP gets this. The images hold only what the Dockerfile copies in, so there is nothing to find. |

## 12. Backup and restore

(The uptime monitor is in section 11. It reads `/api/public/live`, not the Vercel address, because Vercel answers even when the VM is off. To set it up again: UptimeRobot, new monitor, type HTTP(s), that URL, every 5 minutes, alert by email. Its Test Notification button checks that the email arrives.)

Snapshots are off to stay free, so this is the only copy of the data outside the live database.

**What is saved.** The whole `evlos` database: every table and every row (Students, Punches, Leaves, Finalized Days, the outbox, Report Recipients, Rector logins as password hashes, the Device, the audit log) and the migrations record. Not saved: the code (it is on GitHub), `deploy/.env` (keep its secrets yourself) and the Docker images (rebuilt from the code).

**How.** `deploy/backup.sh` runs `pg_dump` inside the PostgreSQL container, checks that the file is not empty and that `pg_restore` can read it, and only then names it `~/evlos-backups/evlos-<IST date>_<time>.dump`. It then keeps the newest 90 files and removes older ones. A failed run stops before anything is removed. No password is needed: `pg_dump` runs inside the container. The files are not encrypted, so anyone who has one can read every Student's data: keep them private, never commit or email them.

**Disk.** A file was 32 KB on 9 Nov (test data only) and stays a few MB at most with the 354 Students of the Rector's list, so 90 files fit easily on the 30 GB disk.

**Done on 9 Nov:** all four checks below passed, a copy was downloaded to the author's PC, and the cron line was installed.

### First run and checks

```
cd ~/EVLOS && git pull
```

1. **It fails loudly.** With a wrong container name it must print `backup FAILED` and leave no `.dump` file:

   ```
   EVLOS_BACKUP_CONTAINER=wrong-name EVLOS_BACKUP_DIR=~/backup-test bash ~/EVLOS/deploy/backup.sh
   ls -la ~/backup-test
   ```

2. **A real backup:**

   ```
   bash ~/EVLOS/deploy/backup.sh
   ls -lh ~/evlos-backups
   ```

3. **Old files are removed.** Five runs keeping 3, in a test folder, must leave 3 files:

   ```
   for i in 1 2 3 4 5; do EVLOS_BACKUP_DIR=~/backup-test EVLOS_BACKUP_KEEP=3 bash ~/EVLOS/deploy/backup.sh; sleep 1; done
   ls ~/backup-test
   rm -r ~/backup-test
   ```

4. **The restore drill.** Restore the newest file into a scratch database, compare the numbers with the live one, then drop the scratch database. Never restore over `evlos`.

   ```
   latest=$(ls -1 ~/evlos-backups/evlos-*.dump | tail -n 1)
   docker exec evlos-postgres-1 createdb -U evlos evlos_restore_test
   docker exec -i evlos-postgres-1 pg_restore -U evlos -d evlos_restore_test --no-owner < "$latest"
   for db in evlos evlos_restore_test; do docker exec evlos-postgres-1 psql -U evlos -d $db -c "SELECT '$db' AS db, (SELECT count(*) FROM students) AS students, (SELECT count(*) FROM punches) AS punches, (SELECT count(*) FROM leaves) AS leaves;"; done
   docker exec evlos-postgres-1 dropdb -U evlos evlos_restore_test
   ```

   The two rows must show the same numbers.

### Every night

```
crontab -e
```

The first time it asks for an editor: choose `nano`. Add this line at the end, save with Ctrl+O, Enter, and exit with Ctrl+X:

```
0 19 * * * bash /home/doshiname/EVLOS/deploy/backup.sh >> /home/doshiname/evlos-backups/backup.log 2>&1
```

19:00 UTC is 00:30 IST, after the 23:30 Daily Report. `crontab -l` shows it. The next morning, `ls -lh ~/evlos-backups` shows a new file and `tail ~/evlos-backups/backup.log` a line `saved evlos-...dump`.

### Copy to Google Drive (optional)

`backup.sh` can also copy each new backup to Google Drive with **rclone**, a free command-line tool for cloud storage. It uses the `drive.file` permission: rclone sees only the files and folders it created itself, never the rest of the Drive. It never deletes anything on Drive, so Drive keeps every night's file. A failed upload keeps the local backup and ends the run with an error in `backup.log`. Without `EVLOS_BACKUP_DRIVE` the script behaves as before.

The token that rclone gets is a secret: anyone who has it can read and delete the files rclone created (a deleted file stays in Drive's trash for 30 days). It lives only in `~/.config/rclone/rclone.conf` on the VM, readable only by you. A dump holds every Student's data, so turn on 2-step verification for the Google account, and set this up before the real Students are loaded if you can. To cancel the access: Google Account, Security, Third-party access, rclone, Remove access.

The menu wording of `rclone config` differs a little between versions. These steps were run on the VM on 10 and 11 Nov (rclone from Ubuntu 24.04's package source, the token made with a portable rclone on the PC). The first nightly upload by cron arrived at 00:30 IST on 11 Nov, and a restore from the Drive copy into a scratch database gave the same row counts as the live database (step 6, 10 Nov).

1. **Install rclone on the VM:**

   ```
   sudo apt-get install -y rclone
   rclone version
   ```

2. **Install rclone on your PC** (it opens the browser for the Google login):

   ```
   winget install Rclone.Rclone
   ```

   Close and reopen PowerShell, then run:

   ```
   rclone authorize "drive" --drive-scope drive.file
   ```

   A browser opens: sign in to the Google account that should hold the backups and allow access. PowerShell then prints a line of text in curly brackets between `Paste the following into your remote machine --->` and `<---End paste`. Copy that whole `{...}` line. It is the token, so keep it private.

3. **On the VM, create the remote:**

   ```
   rclone config
   ```

   Answer: `n` (new remote), name `evlos-drive`, storage `drive` (type the word, or its number in the list), Client ID and Client Secret empty (press Enter), scope `drive.file` (the option "Files created by rclone only"), service account file empty, advanced config `n`, "Use web browser to automatically authenticate" **`n`**, then paste the token from step 2 at `config_token>`, shared drive `n`, keep this remote `y`, and quit with `q`.

   ```
   chmod 600 ~/.config/rclone/rclone.conf
   ```

4. **Check it:**

   ```
   rclone mkdir evlos-drive:evlos-backups
   rclone lsd evlos-drive:
   ```

   `lsd` must list `evlos-backups`, and the folder appears in Google Drive.

5. **One real upload:**

   ```
   cd ~/EVLOS && git pull
   EVLOS_BACKUP_DRIVE=evlos-drive:evlos-backups bash ~/EVLOS/deploy/backup.sh
   rclone ls evlos-drive:evlos-backups
   ```

   The last line of the first command's output says `uploaded ... to evlos-drive:evlos-backups.` and the file is in the Drive folder.

6. **Restore from Drive, once, to prove it:**

   ```
   mkdir ~/drive-restore && rclone copy evlos-drive:evlos-backups ~/drive-restore
   ls -lh ~/drive-restore
   ```

   Then run check 4 of "First run and checks" above on one of those files, and `rm -r ~/drive-restore`.

7. **Every night.** Add the setting to the cron line (`crontab -e`):

   ```
   0 19 * * * EVLOS_BACKUP_DRIVE=evlos-drive:evlos-backups bash /home/doshiname/EVLOS/deploy/backup.sh >> /home/doshiname/evlos-backups/backup.log 2>&1
   ```

   The next morning `tail -n 3 ~/evlos-backups/backup.log` shows a `saved` line and an `uploaded` line, and the new file is in Drive.

If the log says `the upload ... failed`, the usual cause is an expired or removed token: repeat steps 2 and 3 (choose `e` to edit the existing remote).

### A copy on your PC

In the browser SSH window, open the gear menu, **Download file**, and enter the full path, for example `/home/doshiname/evlos-backups/evlos-2026-11-10_003001.dump`. Keep the copy somewhere private.

### Looking at a backup in pgAdmin

1. In your local PostgreSQL (version 16 or newer, or `pg_restore` refuses the file), create a new database such as `evlos_vm_copy`. Never use `evlos` or `evlos_test`.
2. Right-click it, **Restore...**, Format **Custom or tar**, choose the file, and tick **No owner**.
3. Browse Schemas, public, Tables, and right-click a table, **View/Edit Data**.
4. Delete the database when done. The password pgAdmin asks for is your local server's, never the VM's.

### Recovering everything

After losing the VM or the database: set up the VM again (sections 3 to 5, but skip creating the Rector), copy the newest backup back onto the VM (SSH window, gear menu, **Upload file**), then restore it into the new, empty `evlos` database and start everything:

```
cd ~/EVLOS/deploy
docker compose up -d postgres
docker exec -i evlos-postgres-1 pg_restore -U evlos -d evlos --no-owner < ~/evlos-2026-11-10_003001.dump
docker compose up -d
```

Everything after that backup is lost: at most about a day.

## 13. Not done yet

- The first real Day Finalized. The Punches are checked against the right Students (20 Nov), but the Rector still keeps Leaves on paper, so the Days after 16 Nov stay on Needs Review. Record the Students who are at home as Leaves first, then Finalize.
- The Rector's written agreement for real emails to Students. Until it is kept, Send Notifications is not used, not even for 16 Nov, which was Finalized only as a demo.
- Optional: an address reserved for the Device on the hostel router, if it keeps losing the server once the hostel Wi-Fi is fixed (section 6).

The user list and the feedback log for the pilot are kept privately, outside the repository (`docs/PILOT_TEMPLATE.md`).
