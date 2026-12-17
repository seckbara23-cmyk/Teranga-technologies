# TERANGA-CONTACT-HOTFIX-01 — Corporate contact, email routing and founder privacy

Audience: the owner. What changed on the website, what the audit of the domain's email found, how to switch on `contact@teranga-tech.com`, and the order in which to release. Written 2026-12-17 against production `e81dd82` (deployment `dpl_5Fcas5Fb6xuFYD6WonxdjNu9PSrd`).

**The one rule for the release: do not put this branch in production before step A below is done and test EMAIL-03 passes.** Today the domain has no mail server record, so a message sent to `contact@teranga-tech.com` is not delivered: the sender's provider keeps retrying and returns it days later. The website must not advertise the address before it receives mail.

## 1. What changed on the website

| Before | After |
|---|---|
| The founder's personal Gmail address in the footer of every page, on the Contact and About pages, in the closing band of every page, on the Privacy page (twice), in the structured data (twice) and in the form's failure message | `contact@teranga-tech.com` in all of those places, as a `mailto:` link |
| A phone number as a `tel:` link and a WhatsApp link (footer, Contact, About), `telephone` in the structured data, a WhatsApp fallback after a failed form submission | Removed. No replacement number |
| Contact lists with four rows (WhatsApp, email, phone, office) | Two rows: email and office (`Ngor Almadies, Dakar, Senegal` / `Sénégal`) |
| `whatsapp_click` analytics event | Retired (nothing left to click). `email_click` is unchanged |

The public address is set in one place, `CONTACT.email` in `site/config.mjs`. `main.js` holds the same value for the form's fallback link, and a test fails if the two differ. The test "only the corporate email address is published…" in `tests/site.test.js` fails if a personal mailbox, a `tel:` link, a WhatsApp link or a Senegalese phone number appears in any served file, in either language.

Not changed: the design, the discovery form and its API (`/api/contact`), validation, rate limiting, the honeypot, duplicate protection, lead references, and the inbox that receives the notifications (`LEAD_NOTIFICATION_EMAIL`, a server-side setting in Vercel that is never sent to the browser).

The service descriptions still mention WhatsApp as something we can integrate for clients ("Payments and messaging such as Wave, Orange Money or WhatsApp"). That is an offer, not a contact channel, and it stays.

The French heading on the Contact page keeps its existing wording, "Vous préférez nous joindre directement ?". Changing it to "nous contacter" is a one-line edit in `site/content/fr.mjs` if you prefer that.

## 2. Email audit (2026-12-17)

| Item | Finding | Meaning |
|---|---|---|
| DNS host | Vercel DNS (`ns1/ns2.vercel-dns.com`); the domain is registered through Vercel | Records are added in Vercel → Domains → teranga-tech.com |
| MX for `teranga-tech.com` | **None** | **The domain cannot receive email.** `contact@` does not work yet |
| SPF for `teranga-tech.com` | None | Nothing says who may send for the root domain |
| DMARC (`_dmarc`) | None | No anti-spoofing policy |
| DKIM `resend._domainkey` | Present | Resend signs outgoing mail as teranga-tech.com |
| `send.teranga-tech.com` | CNAME to Resend (its MX and SPF, for bounces) | Resend's return path. Sending only |
| Resend | Sending works: a production form submission on 2026-12-17 was accepted by Resend and arrived in the owner's inbox one second later, from `notifications@teranga-tech.com` | Outbound delivery is proven. It proves nothing about receiving |
| Resend account settings | Not inspected: the Resend connector is not authorized in this session | Domain status and API keys were not read |
| Vercel environment variables | Not listed: the connector answers 403 and the command-line route is not permitted in this session. The production log shows the sender domain `teranga-tech.com` and one recipient | Names and values were not read. The form works with them |
| Customer acknowledgment email | None exists. The form sends one email, to the owner | Nothing to rebrand |

## 3. How to make `contact@teranga-tech.com` work

### Options

| Option | Monthly cost | What it takes | Verdict |
|---|---|---|---|
| **Forwarding service (ImprovMX free plan) for receiving + Resend SMTP for sending from Gmail** | **US$0** | Three DNS records, one alias, one Gmail setting. No code. The original sender is preserved, so Reply works | **Recommended** |
| Resend Inbound + a forwarding function on the website | US$0 | Root MX to Resend, a new webhook endpoint that re-sends each message, a webhook secret, attachment handling. Forwarded mail arrives "from" our own address, and each one counts against Resend's 100 emails a day | More code and more to maintain than the problem needs |
| Cloudflare Email Routing | US$0 | Moving the whole DNS zone from Vercel to Cloudflare | Rejected: a nameserver change puts the website at risk for an email feature |
| Forward Email, free plan | US$0 | The destination address is written in a public DNS record | Rejected: it would publish the private Gmail address |
| A real mailbox (Google Workspace) | About US$7 per user | A subscription | Not needed now. The right move if several people must share the address |

ImprovMX's free plan: 1 domain, 25 aliases, 500 forwarded emails a day. Its paid plans add sending; we do not need them because Resend already sends for this domain. Resend's free plan: 100 emails a day, 3,000 a month, shared with the form notifications.

Google confirmed on 2026-12-16 that Gmail's "Send mail as" for non-Gmail addresses is **not** being removed (support.google.com/mail/answer/17101213). Several vendor articles from autumn 2026 still say it ends in January 2027. They are out of date.

### The result

```
Receiving   someone@client.com ──► contact@teranga-tech.com ──(MX: forwarding service)──► private Gmail inbox
Sending     Gmail, "From: contact@teranga-tech.com" ──► smtp.resend.com (DKIM-signed as teranga-tech.com) ──► client
Form        visitor ──► /api/contact ──► Resend ──► private Gmail inbox          (unchanged)
```

### A. Receiving (about 15 minutes) — required before the website is released

1. Create an account at improvmx.com with the private Gmail address. Add the domain `teranga-tech.com`.
2. In ImprovMX, create the alias `contact` → the private Gmail address. **Delete the catch-all alias `*`** that ImprovMX creates by default, so that only `contact@` is forwarded (less spam, and `notifications@` stays send-only).
3. In Vercel → Domains → `teranga-tech.com` → DNS Records, add:

   | Type | Name | Value | Priority |
   |---|---|---|---|
   | MX | *(empty, the root)* | `mx1.improvmx.com` | 10 |
   | MX | *(empty, the root)* | `mx2.improvmx.com` | 20 |
   | TXT | *(empty, the root)* | `v=spf1 include:spf.improvmx.com ~all` | — |

   Copy the values from the ImprovMX dashboard if it shows different ones. Do not touch the existing records (`send`, `rsend`, `resend._domainkey`, the ALIAS and CAA records): the website and the form notifications depend on them.
4. Wait until ImprovMX shows the domain as verified (usually minutes).
5. **Test EMAIL-03:** from an account that is *not* the private Gmail (Gmail hides a forwarded copy of a message you sent yourself), send a message to `contact@teranga-tech.com`. It must arrive in the private Gmail inbox, with the original sender shown. Check Spam.

### B. Sending as the company from Gmail (about 10 minutes)

1. In Resend → API Keys, create a **new** key: name `gmail-send-as`, permission **Sending access**, domain `teranga-tech.com`. Do not reuse the website's key. Do not paste it in chat or email.
2. In Gmail → Settings → Accounts and Import → "Send mail as" → **Add another email address**:
   - Name: `Teranga Technologies` · Email: `contact@teranga-tech.com` · leave "Treat as an alias" ticked.
   - SMTP server `smtp.resend.com` · Port `465` (SSL) · Username `resend` · Password: the new key.
3. Gmail sends a confirmation code to `contact@teranga-tech.com`. It arrives in the same inbox through step A. Enter it.
4. In the same settings section, choose **"Reply from the same address the message was sent to"**.
5. **Tests EMAIL-05 to EMAIL-08:** send a message from `contact@` to an address you control outside this Gmail account. In the received message, open "Show original" and check: From is `contact@teranga-tech.com`; SPF, DKIM (`teranga-tech.com`) and DMARC say PASS; the private Gmail address appears **nowhere** in the headers. Then reply to it and check the reply comes back to the private inbox.

If the Resend key is ever rotated, update the password in this Gmail setting.

### C. Anti-spoofing (2 minutes, after B passes)

Add in Vercel DNS: TXT, name `_dmarc`, value `v=DMARC1; p=none;`. It declares a policy without blocking anything. Once the form notification and a Gmail reply both show DMARC PASS, change it to `v=DMARC1; p=quarantine;` so that mail forged in the company's name goes to spam.

### D. Replies to form requests — one decision

The form notification is addressed to the private Gmail address, so with the setting from B.4 Gmail answers a prospect **from the private address** unless you pick `contact@` in the From list each time. Two ways to close that gap:

- **D1 (recommended once A has been stable for a few days):** in Vercel → Settings → Environment Variables, change `LEAD_NOTIFICATION_EMAIL` to `contact@teranga-tech.com` for Production and Preview, then redeploy. Notifications then travel through the forwarder to the same inbox, and Reply uses `contact@` automatically. Cost: form leads depend on the forwarding service being up. If you choose this, add the forwarding provider to the Privacy page's "Who processes it" paragraph.
- **D2:** leave the variable as it is (leads never depend on the forwarder) and choose `contact@` by hand when replying.

Do not list both addresses in the variable: each request would arrive twice.

### Loops and duplicates

There is one forwarding rule (`contact@` → Gmail) and Gmail must **not** have an automatic forward back to `contact@`. With that, no loop is possible. The website sends each request once (its duplicate guard is unchanged).

## 4. Acceptance tests

| Test | Expected | Status 2026-12-17 | Evidence or next step |
|---|---|---|---|
| EMAIL-01 | Corporate address displayed | Pass on the branch (local and preview) | 14 pages + 404, EN and FR, desktop and mobile, browser-checked |
| EMAIL-02 | `mailto:` link works | Pass on the branch | Every `mailto:` on every page is `contact@teranga-tech.com`; the form fallback opens a pre-filled message to it |
| EMAIL-03 | External mail to `contact@` reaches Gmail | **Pending: owner, step A** | No MX record exists today |
| EMAIL-04 | Form notification reaches Gmail | Pass in production today (current release); repeat after release | Log "Lead accepted by Resend" 13:29:14 UTC and the message in the inbox at 13:29:14 UTC |
| EMAIL-05 | Reply as `contact@` reaches an external recipient | Pending: owner, step B | — |
| EMAIL-06 | Recipient sees the corporate sender | Pending: owner, step B.5 | — |
| EMAIL-07 | Private Gmail absent from customer-visible headers | Pending: owner, step B.5 ("Show original") | Must be checked on a real message, not assumed |
| EMAIL-08 | SPF, DKIM, DMARC pass | Pending: owner, steps B.5 and C | DKIM for Resend is in DNS; DMARC record not yet created |
| EMAIL-09 | No loops or duplicates | Pending until A and B exist | By design: one forwarding rule, one send per request |
| EMAIL-10 | Existing email keeps working | Pass today; repeat after A | Adding MX and SPF at the root does not touch Resend's records (`send`, `resend._domainkey`) |

## 5. Release order and rollback

1. Owner: step A, then EMAIL-03 passes.
2. Owner: approve and merge the pull request into `master` (this deploys production).
3. Check production: `/contact` and `/fr/contact` show the address and the office and nothing else; view-source of `/` contains no `gmail`, `tel:` or `wa.me`; send one real form request and confirm it arrives (EMAIL-04).
4. Owner: steps B and C, then decision D.

**Rollback of the website:** in Vercel → Deployments, open `dpl_5Fcas5Fb6xuFYD6WonxdjNu9PSrd` (the current production, marked as a rollback candidate) → Promote / Instant Rollback. Then revert the merge commit on `master` so the next deployment does not bring the change back. This restores the old contact details, so use it only for a functional fault.

**Rollback of email:** delete the two MX records and the root TXT record (and `_dmarc` if added). The domain returns to "sending only". Remove the Gmail "Send mail as" entry and delete the `gmail-send-as` key in Resend.

## 6. Exposure that the website change does not remove

- **The GitHub repository is public.** Every commit carries its author's email address, and until this change the documents, README and tests named the private address and the phone number. This branch removes them from the current files, but **they remain in the repository's history**, which anyone can read. The effective fix is to make the repository private (GitHub → Settings → General → Change repository visibility); Vercel keeps deploying a private repository. Rewriting history is the alternative; it is destructive and was not done.
- For future commits, enable GitHub → Settings → Emails → "Keep my email addresses private" and set the local git address to the GitHub no-reply address. The commits of this branch already use it.
- Search engines and web archives may show the old pages for some time. After release, request re-indexing of `/contact` in Google Search Console once it is set up.
- Anyone who already received a reply from the private address knows it.
