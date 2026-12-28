# Remnant Security web estate

Authoritative map of every Remnant Security web property, how each one deploys,
and the specific ways agents have broken them. Machine-readable twin:
[`estate.json`](./estate.json).

Verified **2026-11-23** against the Namecheap Advanced DNS web UI (full record
set), the GitHub Pages API, and live HTTP from this Mac. Re-verify with the
commands in `estate.json → verification` before trusting any row.

---

## 0. Stop conditions

Four operations can cause damage that a `git revert` will not undo. Do not
perform any of them without reading the named section first.

| Operation | Why it is dangerous | Read |
|---|---|---|
| Writing DNS | `dns_records_save` **replaces the entire zone**. The zone carries the Google Workspace MX and DKIM records. A careless write takes down email. | [§4](#4-dns) |
| Deleting a Pages repo or its `CNAME` file | The custom domain stops resolving and GitHub must re-issue the certificate. Clearing a Pages `cname` deletes that file — safe only as half of the §5 round trip, never on its own. | [§5](#5-tls-certificates) |
| Rotating the Kit/ConvertKit key | Breaks lead capture if the deployed bundle still uses it. | `SECURITY.md` |
| Force-pushing `main` on any site repo | Most site repos have an unprotected `main` and every push deploys, so nothing catches you there. | [§3](#3-deploying) |

Everything else here is recoverable.

**Break-glass recovery runbook:** `docs/RECOVERY.md` in the **private**
`remnant-academy` repo. It covers what each layer actually protects against,
how to restore any hostname, the runtime configuration git does not hold, and
the location of the frozen `git bundle` snapshots. It is private because this
repo is public.

---

## 1. The map

One apex, **twenty-six public subdomains**, plus the tailnet-only `wiki.`. Rechecked 2026-12-27 against the GitHub Pages API: every Pages custom domain with a DNS record is listed below. The rows from `games.` to `conductor.` were already live and were added to this file that day. `prismshift` is retired and its site now serves `nightchorus`.

| Host | Repo | Deploys from | Notes |
|---|---|---|---|
| `remnantsecurity.com` + `www` | `Cybersecurity-Training-Links` | **GitHub Actions** on `main` | This repo. Vite build. |
| `academy.` | `remnant-academy` *(private)* | **Vercel** | Serves the APIs the apex calls. |
| `aimodels.` | `aimodels-site` | branch `main` | Added 2026-11-23. Local-AI model archive: model catalog, fleet-fit matrix and recipes. |
| `blog.` | `product-diary` | branch **`gh-pages`** | The only public site not on `main`. |
| `apps.` | `apps-site` | branch `main` | Portfolio index. Editorial rules in §7. |
| `lightfence.` | `lightfence-site` | branch `main` | App source is `~/projects/qix-swift`. |
| `nightchorus.` | `prismshift-site` | branch `main` | Night Chorus. The repo still says `prismshift-site`; the app source is `~/projects/prismshift` (GitHub repo `night-chorus`). The old `prismshift.` host is retired. |
| `snapdog.` | `snapdog-site` | branch `main` | Shipped. |
| `lectern.` | `lectern-site` | branch `main` | Shipped. |
| `letmeretire.` | `letmeretire-site` | branch `main` | Added 2026-11-23. Retirement planning site. |
| `cybersim.` | `cybersim-site` | branch `main` | Shipped. |
| `plumberpuzzle.` | `plumberpuzzle-site` | branch `main` | Shipped. |
| `books.` | `books-site` | branch `main` | |
| `alttab.` | `alttab-site` | branch `main` | Cert repaired 2026-10-14 (§8) |
| `tilepilot.` | `tilepilot-site` | branch `main` | Wired up 2026-10-14 (§8) |
| `statbar.` | `statbar-site` | branch `main` | Added 2026-10-15. Source is `~/projects/statbar/site`, built then rsynced into the clone at `~/projects/statbar-site`. |
| `wiki.` | `grokbot-wiki` *(private)* | A `100.120.153.82` + Caddy `:8447` | **Tailnet-only custom domain since 2026-11-23.** The full wiki is served by Caddy on the Mac mini at `https://wiki.remnantsecurity.com:8447/`; the A record is the mini's Tailscale IP, so the public internet cannot route to it. The old GitHub Pages notice is retired. |
| `aibudgetbuilder.` | `aibudgetbuilder-site` | branch `main` | Added 2026-11-05. Free web tool (not an app); source is `~/projects/aibudgetbuild`, `npm run stage` writes the Pages-ready `stage/` folder (index.html, CNAME, .nojekyll) that is copied into the site repo. Pushing deploys. Listed on apps. and in `sites.ts`. |
| `comfygolf.` | `comfygolf-site` | branch `main` | Added 2026-11-23. Marketing site plus playable browser demo at `/play/`; source overlay `~/projects/site-templates/sites/comfygolf`, game `~/projects/golfprompt/minimax`. |
| `loose-ends.` | `loose-ends-site` | branch `main` (protected) | Added 2026-12-19. Mac app in development; source overlay `~/projects/site-templates/sites/loose-ends`, app `~/projects/loose-ends`. |
| `games.` | `games-site` | branch `main` (unprotected) | Added 2026-12-09. Games index: links the individual game sites. |
| `meridian.` | `meridian-site` | branch `main` (unprotected) | Added 2026-12-09. PC and Steam Deck game in development. |
| `baton.` | `baton` | **GitHub Actions** on `main` (protected) | Repo created 2026-12-17. Served from the product repo itself, not a `-site` repo. |
| `plasticfront.` | `plasticfront-site` | branch `main` (protected) | Added 2026-12-18. Mac and Linux game in development, no download. |
| `strixlive.` | `strixlive` | branch `main`, folder `/docs` (unprotected) | Added 2026-12-18. Served from the product repo, folder `/docs`, not a `-site` repo. |
| `flightdeck.` | `flightdeck-site` | branch `main` (protected) | Added 2026-12-19. Mac and Linux app in private testing, no public installer. |
| `conductor.` | `conductor-site` | branch `main` (protected) | Added 2026-12-20. Free app for Mac, Linux and Windows; source `~/projects/conductor-fleet`. |
| `consulting.` | `consulting-site` | branch `main` (protected) | Added 2026-12-27. Consulting service: private AI, automation, backup and IT help. Not an app, so it is linked from the apex nav and footer and the apps. nav and footer, not from `appSites`. Static, no build; the repo is `~/projects/trimbletech`. |

**Not public web properties.** `prismshift.remnantsecurity.com` is retired
(its site is now `nightchorus.`). `leavingkentucky.remnantsecurity.com` has a
Pages custom domain in `leavingkentucky-site` but no DNS record, so it is not
live. `deepseek.` and `hermes.` are A records for Tailscale-only services, not
public sites.

### Naming traps

- **`qix-swift` is Lightfence.** The folder, the Xcode project (`QixForge`) and
  the bundle id (`com.iantrimble.qixforge`) all use the old name. Only the
  shipping title is Lightfence.
- **This repo is `Cybersecurity-Training-Links`,** not `remnantsecurity.com`.
  The local folder is `~/projects/remnantsecurity.com`. They do not match, and
  renaming the GitHub repo is blocked because another repo already holds that
  slug. `GEMINI.md` and `QWEN.md` were auto-generated under the old name and
  were wrong for months; do not reintroduce their claims.
- A second folder, `~/projects/Cybersecurity-Training-Links`, is a stale
  fallback copy. It is not the working tree.
- **`prismshift-site` is Night Chorus.** The repo name and its GitHub description
  still say Prism Shift; its Pages custom domain is `nightchorus.remnantsecurity.com`.
  The old `prismshift.` host has no DNS record. Do not add it back.
- **`grokbot-wiki` is private.** The full wiki is not published; the public host is a neutral notice in `grokbot-wiki-public`. Do not re-enable Pages or push a full build to `gh-pages`.

---

## 2. Adding a new app subdomain

Every app subdomain has the same shape. Follow it exactly.

1. Create a **public** repo named `<app>-site`. Pages custom domains require
   public on this plan.
2. Put a `CNAME` file at the repo root containing the bare hostname — no
   scheme, no trailing slash, no blank second line.
3. Enable Pages on `main`, path `/`:
   ```sh
   gh api -X POST repos/itrimble/<app>-site/pages \
     -f 'source[branch]=main' -f 'source[path]=/'
   ```
   Pages reads the `CNAME` file and sets the custom domain itself.
4. Add the DNS record: `CNAME <app> -> itrimble.github.io.` — see §4, and
   never send a partial record set.
5. Wait for the Let's Encrypt certificate GitHub provisions automatically,
   then enforce HTTPS. It cannot be enabled before the cert exists, and if it
   never appears see §5:
   ```sh
   gh api -X PUT repos/itrimble/<app>-site/pages -F https_enforced=true
   ```
6. List it on `apps.remnantsecurity.com` under the right section (§7) and in
   `src/data/sites.ts → appSites` in this repo.

Skipping step 5 is how `alttab` ended up plaintext-only.

---

## 3. Deploying

**Anything that reaches `main` deploys.** Use a branch and a pull request on
every repo, whether or not GitHub enforces it. Read from the GitHub API on
2026-12-28:

- **Pull request and a passing check required:** `Cybersecurity-Training-Links`,
  `product-diary`, `apps-site`, `aimodels-site`, `loose-ends-site`, `baton`,
  `plasticfront-site`, `conductor-site`, `consulting-site`.
- **Passing check required, pull request not required:** `flightdeck-site`.
- **Not protected, so the only gate is the one you run:** `lightfence-site`,
  `prismshift-site`, `snapdog-site`, `lectern-site`, `cybersim-site`,
  `plumberpuzzle-site`, `books-site`, `alttab-site`, `tilepilot-site`,
  `statbar-site`, `aibudgetbuilder-site`, `letmeretire-site`, `comfygolf-site`,
  `games-site`, `meridian-site`, `strixlive`.
- **Protection unavailable (private repo on the free plan):** `remnant-academy`,
  `grokbot-wiki`.

Check one: `gh api repos/itrimble/<repo>/branches/main/protection`.

### Static sites (every `-site` repo)

Merge to `main`. Pages rebuilds in roughly 30–90 s. Then confirm the live bytes:

```sh
curl -s https://<host>.remnantsecurity.com/ | wc -c   # compare to local
```

### This repo (the apex)

A Vite build runs in CI, so a local build only reproduces the deployed bundle
if you pass the same env var CI passes:

```sh
VITE_ACADEMY_URL=https://academy.remnantsecurity.com npm run build
```

Without it the minifier folds the constant and you get a **different hash** for
identical source. Always build with it before comparing anything to production.

The full discipline, which has caught real regressions:

1. **Baseline.** Run `npm ci` first, then build with the CI env and compare
   your `dist/assets/index-*.js` filename to the one the live page references.
   A match is a strong signal. **A mismatch is not proof that something is
   wrong** — see below.
2. **Record counts** for every feature that must survive:
   `grep -o -i <term> dist/assets/index-*.js | wc -l`.
3. Make the change. `npm run lint && npm run build` must both exit 0.
4. **Re-count.** Only the terms you intended should move.
5. Push, then `gh run watch <id> --exit-status --interval 10`.
6. Confirm the live bundle filename matches the build you audited, and that the
   live bytes are identical.

> **The bundle hash is not a fingerprint of the source.** On 2026-10-14 the
> apex hash moved from `index-DJlHaEpP.js` to `index-DHlWHRnq.js` across two
> commits that touched **only Markdown and JSON** — `git diff --name-status`
> over the range listed nothing but docs, `package-lock.json` was untouched,
> and the byte count was identical at 667384 either side. A clean
> `npm ci` build reproduced the new hash byte for byte, and the content audit
> was unchanged on every term.
>
> So treat a hash mismatch as a prompt to investigate, not a verdict. What
> actually settles it is: does a clean lockfile build reproduce what is live,
> and does the count-based audit show only the terms you intended? If both
> hold, the deploy is sound whatever the filename says.

> **Do not diff minified bundles.** Adding a single binding makes esbuild
> rename identifiers through the rest of the file — a 9-line source change
> produced ~190 KB of textual difference. Byte-region diffs and string-literal
> diffs are worthless here. The count-based audit above is immune to renaming
> and is the correct tool.

Release gate for the funnel, after deploying:
`CAREER_PLAN_QA_EMAIL=<inbox> npm run release:verify`.

---

## 4. DNS

Namecheap BasicDNS. Nameservers `dns1`/`dns2.registrar-servers.com`.
Full zone export, 29 records (28 host + MX), captured 2026-11-23 from the
authoritative nameservers *after* the Pages challenge fix below:
`~/dns-backups/remnantsecurity.com-2026-11-23-post-comfygolf.json` (the
pre-change backup is next to it). That is a point-in-time export, not a live
mirror — re-export after every change. All eighteen Pages hostnames are
`verified` as of that capture.

**The zone carries Ian's email.** `MX @ -> SMTP.GOOGLE.COM`, plus the DKIM and
site-verification TXT records.

The Namecheap MCP tool `dns_records_save(domainName, records, force)` takes the
**whole record array and replaces the zone**, mirroring Namecheap's `setHosts`
API. Calling it with only the record you want to add deletes the other 28 and
takes down email.

Procedure:

**Rule: back up before every DNS change, no exceptions.**

1. `dns_records_get` (`take: 500`) and save the result to `~/dns-backups/<domain>-<date>-<reason>.json`, outside any site repo (pushing to those deploys). Confirm the item count equals `total`. Also keep a `dig` copy of the answers.
2. Build the target set as *every existing record, verbatim* + your new one.
3. Save, passing the complete array.
4. Verify against the authoritative server, not a cache:
   ```sh
   dig +short @dns1.registrar-servers.com CNAME <host>.remnantsecurity.com
   ```
5. Confirm MX and DKIM still resolve.

Last run, 2026-10-15 (`statbar` CNAME): backup of 21 records, then saved all 21 plus the new record (22 saved), re-read the zone (22, identical), dig verified MX, apex A/TXT, DKIM and existing CNAMEs. The save did not remove records here, but keep sending the full set. `lightfence` is stored as `Itrimble.github.io.` (capital I); pre-existing and harmless. In zsh, split `"TYPE name"` strings with `${=var}`, or dig returns empty and looks like an outage.

Run 2026-10-16 (Pages domain verification), web UI, single-field edit: the `_github-pages-challenge-itrimble` TXT had been entered with the domain included in the Host field. Namecheap appends the zone itself, so the record had been sitting at the doubled name `_github-pages-challenge-itrimble.remnantsecurity.com.remnantsecurity.com` — present, holding the correct token, and invisible to GitHub. All thirteen Pages hostnames then in the estate read `protected_domain_state: unverified` as a result, which leaves a custom domain open to takeover whenever its Pages config lapses.

Host corrected, value untouched, verified at <https://github.com/settings/pages>. Verifying the apex covers every immediate subdomain, so one action moved all thirteen then-existing Pages hostnames to `verified`. **Never delete that TXT record** — removing it un-verifies the whole estate. The edit was done in the web UI precisely to avoid a replace-all zone write for a one-field change; MX, DKIM, apex A and the site-verification TXT were re-checked afterwards and are intact.

The general lesson: a Host field takes the host, not the FQDN, and both Namecheap and GitHub show the zone greyed-out beside the input, which is what invites typing it in. A record can exist, hold the right value, and still be at the wrong name. Verify by querying the name the *consumer* queries, not by reading the provider's UI back.

Run 2026-11-23 (`comfygolf` CNAME): the pre-change backup held 27 host records
+ MX; one CNAME was added in the Namecheap web UI (per-record, no replace-all);
the re-read held 28 host + MX, and `dig @dns1` returned `itrimble.github.io.`.
MX, DKIM and apex/www were re-checked. Backups:
`~/dns-backups/remnantsecurity.com-2026-11-23-{pre,post}-comfygolf.*`.
The local Tailscale resolver (100.100.100.100) then held the old NXDOMAIN for its
3601 s SOA minimum; public resolvers and Pages were correct, so flush
`dscacheutil`/`mDNSResponder` or restart Tailscale rather than changing DNS.

Run 2026-12-19 (`loose-ends` CNAME), through the MCP: backup of 44 records, each checked against `dig @dns1`; sent all 44 plus the new one (45 saved); re-read 45 and every old answer was unchanged. The tool now describes itself as adding to the zone, not replacing it, and sits behind `catalog_execute_write`. That was not tested with a partial set, so keep sending the full one. Backup: `~/dns-backups/remnantsecurity.com-2026-12-19-pre-loose-ends.json`.

Run 2026-12-27 (`consulting` CNAME): the record was already answering from `dig @dns1` when the agent checked, so the agent wrote nothing; the Namecheap MCP was not connected. No full zone export was taken. MX, DKIM, apex A/TXT, the Pages challenge TXT and `www` were compared before and after and are identical; they are saved in `~/dns-backups/remnantsecurity.com-2026-12-27-{pre,post}-consulting.dig.txt`. DNS resolved before Pages was enabled, and the certificate was approved within a minute.

Codex refuses this tool in `codex exec` — it is marked approval-required and
exec runs with `approval: never`. The only override also disables sandboxing
entirely, so do not use it. Run codex interactively and approve, or use the
Namecheap web UI, whose per-record editing has no replace-all risk.

---

## 5. TLS certificates

**Every certificate in the estate is Let's Encrypt, and GitHub Pages requests
and renews them automatically.** There is no certbot, no ACME client and no
cron job on any machine. Certificates last 90 days and GitHub rotates them on
its own. Nothing here needs a human on a schedule.

Provisioning is triggered by **setting the Pages custom domain while the DNS
record already resolves**. That ordering is the whole game.

### The failure mode

If the custom domain was set *before* DNS existed, GitHub may never retry, and
it does not tell you. The symptom is specific and easy to test for: the Pages
API response has **no `https_certificate` object at all** — not a certificate
in a failed state, but the field missing entirely.

```sh
gh api repos/itrimble/<repo>/pages --jq '{cname,https_enforced,cert:(.https_certificate.state // "NONE")}'
```

A healthy property returns `"cert": "approved"`. A broken one returns
`"cert": "NONE"`. That one command distinguishes them.

### The repair

Re-saving the same domain does nothing — it has to be cleared and re-set, which
is what forces GitHub to re-run the DNS check and request a certificate:

```sh
gh api -X PUT repos/itrimble/<repo>/pages -f cname=''
gh api -X PUT repos/itrimble/<repo>/pages -f cname=<host>.remnantsecurity.com
# wait ~1 min for https_certificate.state to reach "approved", then:
gh api -X PUT repos/itrimble/<repo>/pages -F https_enforced=true
```

> **Clearing the cname deletes the `CNAME` file from the repo.** Re-setting it
> recreates the file, so the round trip is safe — but do not stop halfway, and
> confirm the file is back:
> `gh api repos/itrimble/<repo>/pages/../contents/CNAME`.

If `main` is protected, clearing the cname is refused (422, seen 2026-12-19 on `loose-ends-site`). Leave the protection on. `gh api -X DELETE repos/itrimble/<repo>/pages` and create it again: it reads the `CNAME` file and asks for the certificate.

`https_enforced` cannot be set before the certificate exists. Skipping that
last step is what left `alttab` serving plaintext for months.

**What it looks like while it runs.** The state goes
`NONE` → `authorization_pending` → `approved`, usually inside a minute. Do not
give up at `authorization_pending`.

**A failed build here is usually noise.** The clear and the re-set can trigger
two Pages builds seconds apart, and the first often fails — leaving
`pages.status == "errored"` for a few minutes while the host already serves
perfectly. Check the build list before believing it:

```sh
gh api repos/itrimble/<repo>/pages/builds --jq '.[0:2][] | "\(.status) \(.created_at) \(.error.message // "")"'
```

If the newest build is `built`, the error was transient. Judge by what the
hostname actually serves, not by `pages.status` alone.

### Auditing the whole estate

```sh
for h in $(python3 -c "import json;print(' '.join(p['domain'] for p in json.load(open('docs/estate.json'))['properties']))"); do
  printf '%-34s %s\n' "$h" "$(echo | openssl s_client -servername $h -connect $h:443 2>/dev/null \
    | openssl x509 -noout -enddate 2>/dev/null | sed 's/notAfter=//' || echo 'NO CERT')"
done
```

Run it from the mini or the MBP, not Neo (§9).

---

## 6. This repo

React 19 + TypeScript + Vite + Tailwind v4. Single page.

`src/App.tsx` renders, in order: `SiteNav`, `HeroSection`, `BuiltStrip`,
`AboutSection`, `ValuePropsSection`, `CareerPlanSection`, `CareerPathsSection`,
`CertificationSection`, `LeadMagnetSection`, `ResourcesSection`,
`CoursePreviewSection`, `QuickSurveySection`, `PricingSection`,
`WaitlistSection`, `AppsBooksSection`, `LecternSection`, `SupportSection`,
`PrivacySection`, `Footer`.

> `SocialProofSection.tsx` exists in `src/components/landing/` but is
> **deliberately not rendered** — it carried unverified stats and testimonials.
> Do not wire it back in.

Content lives in `src/data/` as typed modules. The estate's own links are in
`src/data/sites.ts`: `appSites`, `bookSites`, `blogHref`, `contactEmail`.
Adding a subdomain means adding it there too.

The public contact address is **`iantrimble@remnantsecurity.com`** everywhere.
Some older drafts in app repos say `hello@`; that is wrong.

See `AGENTS.md` for code style, structure and the `pdf-source/` ↔ `public/`
path dependencies, and `SECURITY.md` for the credential rules.

---

## 7. apps.remnantsecurity.com editorial policy

The page's own stated promise is "Public apps, labeled honestly." It has three
sections and the boundaries are deliberate:

| Section | Means |
|---|---|
| **Flagship — shipped** | Has a verified store listing. |
| **Coming soon — public site live, store listing pending** | Has its own public page but no store listing. |
| **Portfolio-only — not shipped as public apps** | Local projects, LAN sites, placeholders. |

**Never add an `apps.apple.com` CTA for an app whose listing you have not
verified.** The page says so in its own copy. An app moves up a section when
the thing that defines that section becomes true — not when it feels ready.

---

## 8. Known defects and conflicts

**`alttab.remnantsecurity.com` — fixed 2026-10-14.** It had served plaintext
only: `http` 200, `https` nothing, `https_enforced` false, and the Pages API
returned **no `https_certificate` object at all**, meaning GitHub had never
even requested one. Almost certainly because the custom domain was set before
the DNS record existed.

Re-saving the same domain did **nothing** — the record has to be cleared and
re-set to force the DNS re-check. After that the certificate reached
`approved` within a minute. It now has a Let's Encrypt certificate valid to
2027-01-12 with HTTPS enforced. Procedure in §5.

**`tilepilot.remnantsecurity.com` — wired up 2026-10-14.** It had been
dangling: Pages held the custom domain but no DNS record existed, so nothing
resolved and no certificate could be issued. The repo had held a complete,
finished marketing site since 2026-07-18.

Ian added `CNAME tilepilot -> itrimble.github.io.` and the §5 procedure brought
it up — same missing-`https_certificate` symptom as `alttab`, same clear and
re-set repair. All six pages serve 200 behind a Let's Encrypt certificate valid
to 2027-01-12, with HTTPS enforced. The first Pages build after the swap
errored and the next one succeeded; see the note in §5.

It is not junk: the repo holds a complete marketing site — index, features,
pricing, changelog, privacy and support — last pushed 2026-07-18. It was built
and never wired up. To finish it, add `CNAME tilepilot -> itrimble.github.io.`
(§4, and send the complete record set), then run the certificate procedure in
§5. To abandon it, clear the domain from the Pages config so nothing claims a
hostname that does not resolve.

**Prism Shift publication is consolidated on GitHub Pages.** The user approved
`microsites/prismshift` (“Keep the current preview”) and requested soundtrack
playback. That approved composition was published into `itrimble/prismshift-site`
on October14, commit839ad9d, preserving CNAME/support/privacy and current DNS.
The microsite here is the maintained source and local preview, not a second host.
Private design/provenance/verification notes live in `docs/prismshift-site` and
are excluded from publication. No Vercel project or DNS migration is required.
Live HTML/styles/gallery code and soundtrack MP4 were checked byte-for-byte;
native browser Play/Pause and15 gallery entries were verified. A build uploaded
to App Store Connect alone does not establish a public download; public copy
continues to label development status until distribution is verified.

---

## 9. Environment traps

These cost real time on this fleet.

- **zsh does not word-split unquoted variables.** `for x in $LIST` iterates once
  with the whole string, and `$CURL_OPTS` is passed as one giant argument. Use
  an array or `${=VAR}`.
- **Never pipe `codex exec` into `head`.** The `SIGPIPE` kills codex mid
  tool-call, which can abort an operation halfway. Redirect to a file and grep
  the file.
- **Neo's resolver caches negative lookups.** After a new hostname is created,
  `dig` succeeds while `curl` still reports "could not resolve", sometimes for
  many minutes. `sudo killall -HUP mDNSResponder`, or just verify from the mini
  or the MBP — which is better practice anyway.
- **The mini runs Python 3.9** — no `tomllib`. Verify codex TOML with
  `codex mcp get <name>` instead of parsing it.
- **`$?` after a pipeline is the last command's status**, not the first.
- The apex bundle contains the string `vercel.app`. It is inside a vendor list
  of ephemeral-host suffixes (`["herokuapp.com","vercel.app","netlify.app"]`),
  not a stale academy origin. Do not "fix" it.

---

## 10. Open items

Done 2026-10-14: `alttab` certificate repaired and `tilepilot` wired up (§8).
Every hostname in §1 now serves 200 behind a valid certificate, and all thirteen
Pages repos report `https_enforced=true` with `cert=approved`.

> **Ownership:** the Prism Shift web app is being worked on in a separate Codex
> session. Do not edit `microsites/prismshift`, `docs/prismshift-site/` or the
> `prismshift-site` repo from here without checking with Ian first.

- **Rotate the Kit/ConvertKit `api_secret`.** Public since ~10 Oct. The
  deployed site no longer uses it, so rotating breaks nothing. **Ian only** —
  it lives in the Kit dashboard.
- **Run the email half of the release gate.** The rest now passes; see below.
  `CAREER_PLAN_QA_EMAIL=<inbox> npm run release:verify` posts a real message
  through the server-side provider, so run it when you can check the inbox.
- **Confirm the Markdown download writes a file.** The button fires and the UI
  reports success, and the server download endpoint is asserted by the gate,
  but no `.md` appeared on disk when driven through browser automation. One
  manual click settles whether that is a profile artefact or a real bug.
- The stale `release/web/` package in `~/projects/prismshift` still advertises
  `hello@` and pre-launch URLs; its `metadata/en-US/` URLs are already correct.
  That tree belongs to the Codex session — see the ownership note above.
- `~/projects/Cybersecurity-Training-Links` is still in place as a fallback.
  Retire it once this folder has proven itself. **Ian's call.**

### Verified 2026-10-14

`npm run release:verify -- --skip-email` **passes** against the live site:
marketing funnel and client credential boundary; career-plan CORS, untrusted
origin rejection, duplicate-roadmap rejection, download, roadmap and routing.

The gate had been **broken since the 13 Oct academy move** — its
`defaultAcademyUrl` still named the retired `.vercel.app` origin, so the
"bundle targets the verified academy origin" assertion failed for everyone.
Fixed in `scripts/verify-career-plan-release.mjs`; it now passes with no
arguments. If the academy origin ever moves again, that constant moves with it.

The funnel was clicked end to end in a browser: all seven questions, scoring
(manager + strategic + risk/policy answers resolved to GRC Analyst /
Compliance Specialist with credible alternatives), and `localStorage` resume
survived a full page reload.

### The snapshot branch is not deletable

`snapshot/career-plan-funnel-20261013` (`d380fca`) holds **one commit that is
not in `main`** and is **not an ancestor** of it. It fails the three-check rule
in `Handover.md`, so removing it would discard history rather than tidy up —
regardless of the funnel now being exercised. Keep it, or discard it knowingly.

---

## 11. Toolchain prerequisites

`gh`, Node and the **Namecheap MCP server** are what make everything above
actionable, and none of them live in this repo. If this folder has been moved,
cloned, or handed to a new machine, read
**[`TOOLCHAIN.md`](./TOOLCHAIN.md)** first — it has the MCP server URL, the
per-CLI `mcp add` and sign-in commands, the three traps that waste an
afternoon, and the web-UI fallback for when the MCP is unreachable.

---

## 12. SEO and discoverability

Moved to [`docs/SEO.md`](SEO.md) on 2026-10-15, when this file reached the
repo's 500-line limit.

That document holds the per-property checklist, the build-time prerender that
makes the apex readable to crawlers that do not run JavaScript, the
do-not-add-Google-Fonts trap, and the two pages that exist at two hostnames.

**Read it before editing `index.html`, `src/main.tsx`, `src/entry-server.tsx`
or `scripts/prerender.mjs`.** The build fails closed if the prerender produces
an empty page, and the rules that keep hydration matching are written down
there rather than in the code.
