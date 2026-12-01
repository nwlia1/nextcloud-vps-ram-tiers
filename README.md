# Nextcloud VPS: How Much RAM You Need, What FranTech Charges for It, and the Backup Gap Worth Checking First (Full Tier Table)

Four gigabytes of RAM is the realistic floor for a Nextcloud VPS, and 8 GB is where a small team stops noticing the server. On FranTech's Switzerland AMD Ryzen KVM lineup those two sizes cost **$20/month** (4 GB, 1 core, 80 GB NVMe) and **$38/month** (8 GB, 2 cores, 160 GB NVMe). Both come with unmetered bandwidth on a 1 Gbps port and a /48 IPv6 block.

FranTech is not the cheapest place to buy 8 GB of RAM in 2026. OVHcloud lists a 4-vCore / 8 GB VPS from $8.50/month and Contabo advertises its 8 GB plan at €5.50. What the FranTech price buys is bandwidth without a meter, a genuinely large IPv6 allocation, BGP sessions, and detachable storage blocks at $1.25 per 256 GB. Whether that's worth two to four times the RAM-per-dollar of the budget competition depends entirely on what you're going to put next to Nextcloud. Below: the full tier list, the three published sizing standards that disagree with each other, and the parts of a Nextcloud deployment that eat a weekend when nobody warns you.

> **Most readers should take the 8 GB / 2-core tier at $38/month.** It's the first tier with more than one core, which matters once PHP-FPM, MariaDB and Redis are all asking for CPU at the same moment, and 160 GB of NVMe holds a family's photo library before you start renting block storage. A single user syncing documents can drop to the 4 GB tier at $20/month.
>
> 👉 [See FranTech's current VPS tiers and monthly prices](https://my.frantech.ca/aff.php?aff=7343)

## Every FranTech tier on the Switzerland Ryzen KVM lineup

| Plan | RAM / vCPU | NVMe | Price (USD/month) | Order |
| --- | --- | --- | --- | --- |
| CH Ryzen KVM 512MB | 512 MB / 1 core @3.9 GHz+ | 10 GB | $3.00 | [Order](https://my.frantech.ca/aff.php?aff=7343) |
| CH Ryzen KVM 1GB | 1 GB / 1 core | 20 GB | $5.00 | [Order](https://my.frantech.ca/aff.php?aff=7343) |
| CH Ryzen KVM 2GB | 2 GB / 1 core | 40 GB | $10.00 | [Order](https://my.frantech.ca/aff.php?aff=7343) |
| CH Ryzen KVM 4GB | 4 GB / 1 core | 80 GB | $20.00 | [Order](https://my.frantech.ca/aff.php?aff=7343) |
| CH Ryzen KVM 8GB | 8 GB / 2 cores | 160 GB | $38.00 | [Order](https://my.frantech.ca/aff.php?aff=7343) |
| CH Ryzen KVM 12GB | 12 GB / 3 cores | 240 GB | $56.00 | [Order](https://my.frantech.ca/aff.php?aff=7343) |
| CH Ryzen KVM 16GB | 16 GB / 4 cores | 320 GB | $75.00 | [Order](https://my.frantech.ca/aff.php?aff=7343) |
| CH Ryzen KVM 20GB | 20 GB / 5 cores | 400 GB | $95.00 | [Order](https://my.frantech.ca/aff.php?aff=7343) |
| CH Ryzen KVM 24GB | 24 GB / 6 cores | 480 GB | $115.00 | [Order](https://my.frantech.ca/aff.php?aff=7343) |
| CH Ryzen KVM 28GB | 28 GB / 7 cores | 560 GB | $130.00 | [Order](https://my.frantech.ca/aff.php?aff=7343) |
| CH Ryzen KVM 32GB | 32 GB / 8 cores | 640 GB | $145.00 | [Order](https://my.frantech.ca/aff.php?aff=7343) |

Every tier includes 1 IPv4, a /48 IPv6 block, 1000 Mbit unmetered bandwidth and BGP sessions. DDoS protection is listed as available from the 1 GB tier upward; the 512 MB listing omits that line, so confirm coverage if you plan to expose a small box to the open internet. Note the storage curve: RAM doubles from 4 GB to 8 GB and price nearly doubles with it, but disk only doubles too. There's no cheap high-capacity tier here, which is why the block storage add-on matters more than it looks.

FranTech's storefront also advertises plans starting at $2.00/month and shows a 1 GB / 20 GB dedicated KVM slice at $3.50/month, so the Switzerland list above isn't the cheapest thing the company sells. It is the lineup where every tier's specs and price were readable in one place, so it's the one worth planning against.

## Why 4 GB is the floor and 8 GB is the comfortable number

Three sizing guides published by hosting companies disagree, and the disagreement is instructive rather than annoying.

GreenGeeks, citing third-party sizing tests, puts 4 GB at **1 to 5 users** running files, calendars and contacts; 8 GB with Redis and image previews at roughly **10 to 25 users**; and 16 GB at up to about 100 users with full-text search enabled. OVHcloud recommends a **minimum of 8 GB** and suggests 12 GB when a team uses Nextcloud Office or Talk at the same time, while its entry tier covers only one to three users with under 75 GB of files. LightNode states that its Nextcloud template requires **at least 4 GB** and is careful to call that a template requirement rather than an upstream software minimum.

The gap between 4 GB and 8 GB comes from what's being measured. OVHcloud is sizing for concurrent users with collaboration apps running; GreenGeeks is sizing for the smallest box that doesn't annoy a household; LightNode is sizing for its own install script. Nextcloud's manual only gives memory per PHP process: 128 MB minimum, **512 MB recommended**, and at least 256 MB for the built-in updater. Stack a few PHP-FPM workers on top of MariaDB and Redis and 4 GB of total RAM stops looking generous.

There's a second constraint on FranTech specifically. **Every tier from 512 MB through 4 GB has exactly one CPU core.** Nextcloud on a single core is fine for two or three people pushing documents around. Add thumbnail generation, a Redis instance, MariaDB and an upgrade in progress, and the box feels slow for reasons that have nothing to do with RAM. The extra core in the 8 GB tier is half of what you're paying for.

## Does FranTech install Nextcloud for you?

The order page lists KVM specs, IPv4/IPv6, bandwidth and BGP. It doesn't advertise a pre-installed Nextcloud image, and the storefront home page doesn't either. Plan on installing it yourself and ask support before you pay if a template matters to you.

That isn't the norm across the market. Hostinger ships Ubuntu 24.04 with Nextcloud already set up. Contabo installs Nextcloud free of charge with a one-click script. LightNode's template bundles the official Nextcloud image with PostgreSQL and Redis. Each of those saves an hour or two, and each comes with a catch worth knowing: LightNode's template starts on a trusted-localhost setup reachable only through an SSH tunnel, so you still have to configure public HTTPS and `trusted_domains` before the server is usable by anyone else, and its generated admin credentials live in a root-only file you read over SSH. Pre-installed Nextcloud is a head start, not a finished deployment.

If any provider hands you an image, ask which version it ships. Nextcloud released three Hub versions in 2026, and **Hub 25 Autumn no longer receives security fixes**. A template built a year ago can drop you onto an unsupported branch on day one, and the fix is a major-version upgrade you didn't plan for.

## The install checklist that decides whether it runs well

Nextcloud needs 64-bit Linux, PHP 8.3 through 8.5, MariaDB 11.4 and Apache 2.4 or nginx. The current manual is built around RHEL 9, and AlmaLinux 9 matches it, which is why so many hosts default to that. PHP 8.2 or older fails outright.

- **Stack:** nginx terminates TLS and serves the app; PHP-FPM runs the code in worker processes; MariaDB holds file listings, shares and accounts; Redis caches sessions and hot data. Redis also handles file locking, and skipping it makes concurrent sync slower as devices multiply.
- **Database charset:** create the MariaDB database with `utf8mb4`, not `utf8`. This bites later, at the point where you have data.
- **Data directory:** outside the web root. Always.
- **Cron:** a real system cron job calling `cron.php` every five minutes. Background AJAX cron is not equivalent and shows up as a health warning in the admin panel.
- **Trusted domains:** set the real hostname before opening port 443 to the world.
- **Licensing:** a manual install has no per-user fee and no user cap, because the server is AGPL. The 100-user limit people mention belongs to the Docker All-in-One package, not to Nextcloud itself.

👉 [Pick a FranTech tier with enough cores to run PHP-FPM, MariaDB and Redis together](https://my.frantech.ca/aff.php?aff=7343)

## Block storage, backups, and the upgrade that breaks a working server

FranTech's Block Storage Slabs run **$1.25/month per 256 GB**, attach to a VPS like an external drive, and can be detached from one server and attached to another in the same datacenter without rebooting. That's the cheapest way to get past 160 GB on the 8 GB tier without jumping to a $75/month box.

Attached storage is not a backup. Neither is persistent storage in general: LightNode says this outright about its template, and GreenGeeks goes further, keeping no VPS backups at all and telling customers to run their own cron job and copy the result off the server. FranTech's order page doesn't state a backup policy either way, so treat backups as your job until someone tells you otherwise in writing.

A complete Nextcloud backup contains `config/`, `data/`, your custom `apps/` directory and a database dump. Files living on external storage or in an S3 bucket are not in that dump and need a separate copy. If you use S3 as primary storage, the bucket and the database have to be restored together or the file index points at nothing.

Migration follows the same shape every time: put the old server in maintenance mode, copy `config`, `data` and custom apps, dump the database with `mariadb-dump`, restore onto a new server running **the same Nextcloud version**, then run `occ files:scan --all` and `occ maintenance:repair`. Upgrades go one major version at a time. Take a snapshot before you start, because skipping versions is how people end up rebuilding from backups.

## Nextcloud Office and Talk need a server you haven't bought yet

Nextcloud Office, the browser editor for .docx, .xlsx and .pptx files, runs on Collabora or OnlyOffice as a separate service, usually in Docker. Talk's high-performance backend for larger calls does the same. Neither ships inside Nextcloud, and both want memory of their own.

GreenGeeks' VPS doesn't offer Docker at all, so its customers have to point Nextcloud Office at a Collabora instance hosted somewhere else. LightNode is explicit that Collabora and the Talk backend require separate installation and separate resources. OVHcloud's guidance is the clearest number available: 8 GB is the minimum for Nextcloud generally, and **12 GB is the figure for teams using Office or Talk simultaneously**.

On FranTech that's the 12 GB tier at $56/month, or an 8 GB box plus a small second VPS for Collabora. If nobody on your team edits documents in the browser and calls happen on a phone, ignore all of this and stay on 8 GB.

## How FranTech compares on an 8 GB box

| Provider / plan | 8 GB-class specs | Price | Backup included |
| --- | --- | --- | --- |
| FranTech CH Ryzen 8GB | 2 vCPU, 160 GB NVMe, unmetered 1 Gbps | $38.00/mo | Not stated on the order page |
| OVHcloud VPS-2 | 4 vCore, 75 GB NVMe, unlimited traffic | From $8.50/mo | Daily, 24-hour retention |
| Contabo CLOUD VPS 4 | 4 vCPU, 100 GB SSD | €5.50/mo list, with a lower 24-month rate advertised | Not stated here |
| Hostinger KVM 2 | 2 vCPU, 100 GB NVMe, 8 TB bandwidth | $8.79/mo on a 24-month prepay ($210.96 up front), renews at $14.99/mo | Weekly, free |
| GreenGeeks 8 GB | 4 vCPU, 160 GB NVMe | $19.99/mo promotional, $39.99/mo renewal | None |
| LightNode Agency | 4 vCPU, 50 GB NVMe, 2 TB bandwidth | $26.70/mo | Not included |

A few things in that table deserve a closer look than the headline column.

Contabo's page mixes list prices and 24-month promotional rates in a layout that's genuinely hard to parse, so treat its exact promotion as something to confirm at checkout rather than a number to plan around. GreenGeeks shows two different price sets on the same page: the plan cards read $19.99/month for 8 GB with a $39.99 renewal, while the FAQ on that same page quotes $129.95/month for the same tier. The plan cards are closer to what you'd actually be charged today, but the discrepancy is worth knowing about before you compare it to anything else.

On pure RAM-per-dollar, FranTech loses this table by a wide margin. Even after renewal, Hostinger's 8 GB lands at $14.99 and GreenGeeks' at $39.99, and OVHcloud's $8.50 includes daily backups that FranTech's order page doesn't mention at all. Contabo throws in a free Nextcloud install.

What FranTech has that the others in this list don't: storage you can add and detach in 256 GB units, a /48 IPv6 block rather than a single address, BGP sessions if you ever need to announce your own space, and no metered bandwidth to watch. OVHcloud also advertises unlimited traffic on its VPS range, so bandwidth alone doesn't justify the price gap. If you're running Nextcloud next to a media library, a backup target, or anything that moves terabytes, the unmetered port and the $1.25 storage blocks change the arithmetic. If Nextcloud is the only thing on the box, you're paying for capacity you won't use.

One more practical note: budget VPS providers with limited overselling sell out of popular configurations, and FranTech is no exception according to long-running customer discussion. If a tier you want shows availability, that's the moment to take it rather than the moment to keep comparing.

## Which tier to actually order

- **One person, documents, calendar, contacts, two or three devices:** 4 GB / 1 core / 80 GB at $20/month. The 2 GB tier at $10 will boot Nextcloud, but leaves nothing for Redis and MariaDB to breathe with.
- **Three to ten people with photos, previews and Redis enabled:** 8 GB / 2 cores / 160 GB at $38/month. This is the tier most small teams should buy.
- **A team that edits Office documents in the browser or runs group video calls:** 12 GB / 3 cores / 240 GB at $56/month, or 8 GB plus a second small VPS for Collabora.
- **More than 160 GB of files but no more users:** stay on 8 GB and add block storage at $1.25 per 256 GB rather than jumping to the 16 GB tier at $75.

Before you pay, get two answers in writing. First, which Nextcloud version you'll be running and whether it's still receiving security fixes, because Hub 25 Autumn isn't. Second, what backup or snapshot option exists on your tier and what it costs, since the order page is silent on it and self-managed VPS hosting rarely includes backups by default.

👉 [Compare FranTech's VPS tiers and current monthly pricing](https://my.frantech.ca/aff.php?aff=7343)
