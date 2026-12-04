# Book of BS - DNS blocklists

Domain blocklists generated from the Book of BS workbooks (adult sites, plus AI face-swap, head-swap, body-edit and "nudify" sites). Rebuilt and pushed automatically whenever the workbooks change, including each new quarterly volume.

**Domains only.** Performer names and search keywords can't be expressed in DNS, so they are not in these lists.

## Pick a list

| List | What's in it | Size |
|---|---|---|
| **ai-swap** | AI face-swap / head-swap / body-edit / nudify sites + performer-database sites | a few hundred domains |
| **core** | the adult-site list used for hosts-file blocking | about 80,000 |
| **full** | everything in every volume, including the big public feeds | about 1.1 million |

## Subscribe URLs (these never change; the content updates)

| List | Plain domains (Pi-hole, generic) | AdGuard syntax | hosts format |
|---|---|---|---|
| ai-swap | https://raw.githubusercontent.com/rbdz29-coder/book-of-bs-dns/main/lists/ai-swap/domains.txt | https://raw.githubusercontent.com/rbdz29-coder/book-of-bs-dns/main/lists/ai-swap/adguard.txt | https://raw.githubusercontent.com/rbdz29-coder/book-of-bs-dns/main/lists/ai-swap/hosts.txt |
| core | https://raw.githubusercontent.com/rbdz29-coder/book-of-bs-dns/main/lists/core/domains.txt | https://raw.githubusercontent.com/rbdz29-coder/book-of-bs-dns/main/lists/core/adguard.txt | https://raw.githubusercontent.com/rbdz29-coder/book-of-bs-dns/main/lists/core/hosts.txt |
| full | https://raw.githubusercontent.com/rbdz29-coder/book-of-bs-dns/main/lists/full/domains.txt | https://raw.githubusercontent.com/rbdz29-coder/book-of-bs-dns/main/lists/full/adguard.txt | (not provided, too large) |

GitHub's raw links can take a few minutes to show a fresh push. Most DNS tools re-download on their own schedule (Pi-hole: when gravity updates, weekly by default).

## How to subscribe

**Pi-hole:** Lists (or Adlists) > paste the *plain domains* URL > Add. Then Tools > Update Gravity (or run pihole -g). Use core or full; ai-swap if you only want the AI/swap sites.

**AdGuard Home (self-hosted):** Filters > DNS blocklists > Add blocklist > Add a custom list > paste the *AdGuard syntax* URL, name it Book of BS > Save.

**AdGuard DNS (hosted):** Dashboard > Servers > your server > Blocklists > Custom > Add custom blocklist > paste the *ai-swap AdGuard syntax* URL. AdGuard caps custom lists by plan (Personal 1,000 rules, Team 5,000, Enterprise 100,000), so only ai-swap fits Personal. core is too big below Enterprise.

**NextDNS:** it can't subscribe to outside list URLs. Turn on Parental Control > Categories > Pornography for the adult sites, and paste the ai-swap domains into Denylist (open the ai-swap plain domains URL, copy, add them).

**ControlD:** no URL subscription either. Use its built-in adult filters and add the ai-swap domains as custom blocking rules.

Routers and other tools: the hosts-format files work anywhere that reads a hosts file (0.0.0.0 entries).

## Notes

- A block at the DNS level covers a listed domain and, with AdGuard syntax, all its subdomains. Plain and hosts lists name each host explicitly.
- The big general tools that merely include a face-swap feature (for example media.io, perfectcorp.com, wondershare.com) are deliberately not listed, since blocking them would break unrelated use.
- Found a wrong entry? Open an issue.