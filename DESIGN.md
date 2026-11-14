# DESIGN: EVLOS

> **Status.** Checked against the code on 2026-11-14. The before and after of each decision below come from this repository's own history; the commits are named, so each can be read with `git show <commit>`. Terms come from `UBIQUITOUS_LANGUAGE.md`.

## Five rules the product enforces
1. A Punch counts only between 05:30 and 18:00 IST, both included (the Pooja Window).
2. The same Punch uploaded twice is stored once.
3. A Student who was Away for any part of the Pooja Window and has no Punch gets Not Applicable ("-"), never Absent.
4. A Student who was in the hostel for the whole Pooja Window and has no Punch is only Needs Review. He becomes Absent when the Rector Finalizes.
5. A Notification goes to a Student only after Finalize, and at most once per Student per Day.

## Three design decisions
| # | Decision | Principle | `file:line` | Before | Why changed |
|---|----------|-----------|-------------|--------|-------------|
| D1 | An email carries a list of files, kept in a table of their own | Open for extension, closed for change: one more file needs no new column and no change to the `Notifier` port | `apps/api/src/ports/notifier.ts:3` (a file: name and bytes) and `:16` (`attachments: Attachment[]`); the table `apps/api/src/db/schema.ts:115`; old rows moved by `apps/api/migrations/0008_move_outbox_attachments.sql:11` | Commit `eea6532` (4 Nov): `Email.attachment: Attachment \| null` with the content as text (`notifier.ts:4` and `:11` in that commit), and two text columns `attachment_name` and `attachment` in `outbox_emails` (`schema.ts:96` and `:97` in that commit) | An Excel file is binary and does not fit a text column, and a Report email needed two files (Excel and CSV at first). Commit `8fd5b2d` (5 Nov). |
| D2 | The CSV and the Excel Report are written from one shared table | Single responsibility, and one source of truth | `apps/api/src/adapters/report/report-table.ts:38` (`reportTable`), used by `report-csv.ts:22` and `report-xlsx.ts:28` | Commit `16612e7` (4 Nov): `report-csv.ts` itself held the status text (`STATUS_TEXT`, line 13), the sort by room then name (line 32) and the heading and rows (from line 37) | Commit `590194d` (5 Nov) added the Excel Report. Written again for Excel, the same logic would have two copies that could drift apart. Now the cells are decided in one place and each format only writes them, so both files always hold the same cells. |
| D3 | Request limits count each visitor's own address, and every page route is limited before the login check | A boundary: trust only what the edge proxy (Caddy) forwards, and refuse a flood before any other work | `apps/api/src/adapters/http/auth-routes.ts:88` (a limit on every page route, 600 a minute, set at `:42`) and `:92` (the login check, after it); `apps/api/src/index.ts:65` and `:97` (`TRUST_PROXY`); `apps/api/src/adapters/http/public-routes.ts:16` (1200 a minute) | Before commit `9800964` (8 Nov): `rateLimit` with `global: false` (`auth-routes.ts:84`), so only the login routes were limited and the login check ran first (`:86`); the Public Live View allowed 60 requests a minute per address (`public-routes.ts:14`) | Behind Caddy every visitor shares Caddy's address, and every Student on the hostel Wi-Fi shares one internet address, so 60 a minute would block the page once about 30 Students watched, and a flood of requests that were not logged in was not limited at all. Now `TRUST_PROXY=true` only behind Caddy, every page route is limited before the login check, and the Public Live View allows 1200. |

The `Clock` (`packages/core/src/clock.ts:5`) is the principle behind the boundary below, not one of the three: it was written once and never changed, so this repository holds no earlier version to compare with.

## One boundary
The Device adapter (`apps/api/src/adapters/device/`, parser at `parse-attlog.ts:37`). It is where the fingerprint terminal's push protocol, serial numbers and timezone-less timestamps stop. Inside the boundary, the core sees only a Punch with a Student ID and an IST time. This protects the core from the Device vendor: changing the Device, its firmware or its protocol touches the adapter only. A second, smaller boundary is the email provider behind `Notifier`. The core also never reads the system time: it receives a `Clock` (`packages/core/src/clock.ts:5`), so the server's UTC clock and the Device's IST timestamps never mix.

## Known limitations
- Whoever can read the Rector's login inbox can reset the password through "Forgot password?". The login email must be the Rector's own, protected inbox. A reset link is sent once, at the moment it is asked for, and is not retried; if it does not arrive, the Rector asks again.
- A Student with a short Leave late in the Pooja Window (for example leaving at 17:00 IST) gets Not Applicable even if he was in the hostel most of the window. The Rector accepts this. No Pooja Status can be changed by hand.
- A Notification cannot be recalled once Send Notifications is clicked. A Punch After Finalize that arrives after the emails were sent is still shown, but the email has already gone.
- Last Seen only says when the Device last reached EVLOS. While EVLOS itself is down (for example the VM is restarting, or the PC is off when running locally), Last Seen stops too, for that reason alone.
- If the server stops while an email is being sent, that email is never sent and stays "Notification queued" on the Review page. It is not retried, because a retry could send it twice (rule 5).
- An email the email provider refuses three times, 5 minutes apart, is given up and shown as "Notification not sent". It is not sent again. This includes the server being without internet: on 4 Nov the laptop was offline at 23:00 and the Review Reminder went out only on its third attempt. The VM stays online, so this matters mostly while running locally.
- A scheduled email (Review Reminder, Daily Report, Monthly Report) missed while the server was off is sent when it starts again, but only on the same IST Day. One missed on an earlier Day is never sent; the Report can still be downloaded.
- A forgotten Return keeps a Student Away. The Rector is responsible for recording Returns.
- The Device sends plain HTTP, so Punch uploads are not encrypted in transit. Access is limited to known Device serial numbers.
- The Device is told to upload Punches only, which keeps fingerprint templates on the Device. This relies on the Device obeying that setting, so EVLOS also discards any fingerprint upload that still arrives, unread, and never stores it.

- Vidyalaya Presence is worked out from the Leaves as they are when it is asked for. A Leave recorded the next morning changes it, so the Daily Report email of that night can show a Student In hostel who had left; the Monthly Report has the final answer.
- The request limits count addresses. Every Student on the hostel Wi-Fi shares one internet address, so the five login tries are shared by everyone on that Wi-Fi: someone there who keeps trying wrong passwords can stop the Rector logging in from that Wi-Fi for 15 minutes (mobile data still works). The Public Live View allows 1200 requests a minute per address for the same reason.
- EVLOS runs on one small VM (1 GB of memory, Google Cloud Always Free) with no second server. While it is down, the Device keeps its Punches and sends them when it is back, but the Rector's page is unreachable.
- The nightly backups (the newest 90) are kept on the VM's own disk, so alone they would not survive losing the VM. Since 11 Nov each one is also copied to the author's Google Drive and none is deleted there. That copy depends on one rclone token on the VM, which can read and delete the files rclone created (a deleted file stays in Drive's trash for 30 days), and on the Google account staying under the author's control with 2-step verification.
- The HTTPS address `evlos.34-55-12-141.sslip.io` depends on the free sslip.io DNS service, and the short address `evlos.vercel.app` on Vercel. If either is down, the IP address still reaches the Device endpoint, but the Rector's page needs the sslip.io name for its certificate.
- `npm audit` reports 14 moderate findings (2026-11-08), all in development tools (esbuild through the dev tooling, minimatch through ESLint) that never run on the server; the server's own packages have none. Fixing them needs major upgrades of those tools, left for Phase 7.

## AI use
- **Tools:** ChatGPT for the first brainstorming (hostel workflow, Device setup, first diagnostic server); Claude on the web (claude.ai) to continue the brainstorming, analyse the requirements and draft the documents; Claude Code to build the whole project under `AGENTS.md`. No other coding tool was used.
- **Rejected suggestions:** every one is logged in `docs/AI_LOG.md`. One example: Claude suggested a hint that tells the Rector when an Away Student punches ("he seems to be back"). The author rejected it because recording Returns is the Rector's core duty, and the assumption is documented instead.
- **Rule for every change:** the author reads the diff and can explain each file before merging.
