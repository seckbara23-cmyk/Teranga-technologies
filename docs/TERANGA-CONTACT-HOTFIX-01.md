# TERANGA-CONTACT-HOTFIX-01 — Corporate contact, email routing and founder privacy

Audience: the owner. What changed on the website, what the audit of the domain's email found, how to switch on `contact@teranga-tech.com`, and the order in which to release. Written 2026-12-17 against production `e81dd82` (deployment `dpl_5Fcas5Fb6xuFYD6WonxdjNu9PSrd`).

**The one rule for the release: do not put this branch in production before step 1 of the owner checklist is done, test EMAIL-03 passes and the owner authorizes the release.** Today the domain has no mail server record, so a message sent to `contact@teranga-tech.com` is not delivered: the sender's provider keeps retrying and returns it days later. The website must not advertise the address before it receives mail.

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

## 3. Email architecture (approved by the owner, 2026-12-17)

```
Receiving   someone@client.com ──► contact@teranga-tech.com ──► ImprovMX Free ──► private Gmail inbox
Replying    Gmail, "From: contact@teranga-tech.com" ──► smtp.resend.com ──► client
Form        visitor ──► /api/contact ──► Resend ──► private Gmail inbox          (unchanged, never through ImprovMX)
```

| Decision | Detail |
|---|---|
| Inbound | ImprovMX Free: 1 domain, 25 aliases, 500 forwarded emails a day. US$0 |
| Outbound | Resend, for the form notifications (as today) and for replies from Gmail. US$0 |
| Form notifications | Stay addressed directly to the private inbox. `LEAD_NOTIFICATION_EMAIL` does not change, so a forwarding outage can never stop a lead |
| Paid subscriptions | None |

### Why not receive with Resend

Resend can receive mail and hand it to a webhook, but not forward it without code. Received and sent emails share the free plan's 100 a day, and it accepts mail for every address on the domain, so a wave of spam could block the form notifications. Mail received above the quota cannot be opened. The forward function in the installed SDK (6.32.1) sets no Reply-To, so the original sender would be lost unless we wrote our own. Also rejected: Cloudflare Email Routing (needs a nameserver move), Forward Email's free plan (publishes the private address in DNS), Google Workspace (paid).

### Known limits of ImprovMX

Its spam filter can block a legitimate message; switch on the Daily Spam Summary and look at it for the first weeks. It refuses some attachment types (programs and scripts), and Gmail refuses messages above 25 MB. Its documentation does not say how long it retries if Gmail is unavailable. Mail is held briefly in the EU (Paris) and deleted once delivered, according to ImprovMX. The Privacy page names it, in English and French.

## Owner checklist

Do the steps in order. Never paste a password, API key or verification code into chat, email or the repository.

### Step 1 — Receive mail at contact@ (about 15 minutes) · required before the release

1. Go to improvmx.com, create a **free** account with the private Gmail address, and add the domain `teranga-tech.com`.
2. Create the alias `contact` and point it to the private Gmail address. If ImprovMX asks you to confirm that address, open the email it sends and confirm.
3. Delete the catch-all alias `*` that ImprovMX creates by default, so only `contact@` is forwarded. If the free plan does not let you delete it, leave it: the only effect is more spam.
4. In Vercel → **Domains** → `teranga-tech.com` → **Add DNS Preset** → **ImprovMX** → **Add records**. Then check that exactly these three records were added, and add any that is missing by hand:

   | Type | Name | Value | Priority |
   |---|---|---|---|
   | MX | *(empty, the root)* | `mx1.improvmx.com` | 10 |
   | MX | *(empty, the root)* | `mx2.improvmx.com` | 20 |
   | TXT | *(empty, the root)* | `v=spf1 include:spf.improvmx.com ~all` | — |

   If the ImprovMX dashboard shows different values, use the dashboard's. **Do not change or delete** `send`, `rsend`, `resend._domainkey`, or the ALIAS and CAA records: the website and the form notifications depend on them.
5. Wait for the green "Forwarding" badge in ImprovMX (usually minutes, at most 24–48 hours). Switch on the Daily Spam Summary.
6. **Test (EMAIL-03).** From an account that is *not* the private Gmail (Gmail drops or files as spam a copy of your own message), send an email with a small PDF attached to `contact@teranga-tech.com`. Check in the private inbox, and in Spam: it arrived once, the sender shown is the account you used, the "To" is `contact@teranga-tech.com`, and the PDF opens. Press Reply and check that the recipient is the original sender, then discard the draft.

### Step 2 — Authorize the release

Tell Claude that the test passed and that you authorize the merge of PR #9. Merging deploys production.

### Step 3 — Reply as the company from Gmail (about 10 minutes) · needs step 1

1. In Resend → **API Keys** → **Create**: name `gmail-send-as`, permission **Sending access**, domain `teranga-tech.com`. Do not reuse the website's key.
2. In Gmail → Settings → **See all settings** → **Accounts and Import** → "Send mail as" → **Add another email address**:

   | Field | Value |
   |---|---|
   | Name | `Teranga Technologies` |
   | Email address | `contact@teranga-tech.com` |
   | Treat as an alias | **Unticked** |
   | Specify a different "reply-to" address | `contact@teranga-tech.com` |
   | SMTP server | `smtp.resend.com` |
   | Port | `465`, secured connection using **SSL** |
   | Username | `resend` |
   | Password | the new `gmail-send-as` key |

   The reply-to address matters: Google warns that if only the "From" address is changed, replies go to the original Gmail address.
3. Gmail sends a code to `contact@teranga-tech.com`; it arrives in the same inbox through step 1. Enter it.
4. In the same section choose **"Reply from the same address the message was sent to"**. Keep your own address as the default.
5. **Tests (EMAIL-05 to EMAIL-07).** Reply to the message from step 1.6. In the mailbox that receives it, open "Show original" (Gmail) or the message source, and check that:
   - From and Reply-To are `contact@teranga-tech.com`;
   - SPF and DKIM say PASS, with DKIM for `teranga-tech.com`;
   - the private Gmail address appears **nowhere**, including the Sender, Return-Path and Received lines. If it does appear, stop using the address for replies and tell Claude which line shows it.

If this key is ever rotated, update the password in this Gmail setting.

### Step 4 — Anti-spoofing record (2 minutes) · after step 3 passes

In Vercel DNS add TXT, name `_dmarc`, value `v=DMARC1; p=none;`. It blocks nothing. Send one more reply and one form request; when both show DMARC PASS (EMAIL-08) and two quiet weeks have passed, change the value to `v=DMARC1; p=quarantine;`. Do not start at `p=reject`, which some ImprovMX pages suggest: it assumes that ImprovMX is the only sender.

### Step 5 — Make the GitHub repository private (2 minutes) · after the release

See §6 for the verification. GitHub → the repository → Settings → General → Danger Zone → **Change visibility** → **Private**. Claude cannot do this step: the session's rules block repository settings changes. Then tell Claude, who will check that a push still produces a CI run and a Vercel preview.

### SPF, DKIM and DMARC: what changes and why nothing breaks

| Record | Today | After | Effect on the form notifications |
|---|---|---|---|
| SPF on the root | None | `v=spf1 include:spf.improvmx.com ~all` | None. Resend's bounce address is on `send.teranga-tech.com`, which has its own SPF record, so Resend does not need to be listed on the root |
| SPF on `send` | Resend's | Unchanged | — |
| DKIM `resend._domainkey` | Present | Unchanged; also signs the replies sent from Gmail | — |
| DMARC | None | `p=none`, later `p=quarantine` | None at `p=none`. Resend's DKIM signature is for `teranga-tech.com`, which is what DMARC needs |

A domain may have only **one** SPF record. If another sending service is added later, merge it into the same TXT record.

### Replying to a form request

The notification is addressed to the private inbox, so Gmail replies **from the private address** unless you change it. In the reply window, click the From line and choose `contact@teranga-tech.com` **before sending**. This is the price of keeping leads independent of the forwarder.

### Loops and duplicates

There is one forwarding rule (`contact@` → Gmail). Gmail must **not** have an automatic forward to `contact@`. The website sends each request once, and its notifications do not pass through ImprovMX.

## 4. Acceptance tests

| Test | Expected | Status 2026-12-17 | Evidence or next step |
|---|---|---|---|
| EMAIL-01 | Corporate address displayed | Pass on the branch (local and preview) | 14 pages + 404, EN and FR, desktop and mobile, browser-checked |
| EMAIL-02 | `mailto:` link works | Pass on the branch | Every `mailto:` on every page is `contact@teranga-tech.com`; the form fallback opens a pre-filled message to it |
| EMAIL-03 | External mail to `contact@` reaches Gmail | **Pending: owner, step 1** | No MX record exists today |
| EMAIL-04 | Form notification reaches Gmail | Pass in production today (current release); repeat after release | Log "Lead accepted by Resend" 13:29:14 UTC and the message in the inbox at 13:29:14 UTC |
| EMAIL-05 | Reply as `contact@` reaches an external recipient | Pending: owner, step 3 | — |
| EMAIL-06 | Recipient sees the corporate sender | Pending: owner, step 3.5 | — |
| EMAIL-07 | Private Gmail absent from customer-visible headers | Pending: owner, step 3.5 ("Show original") | Must be checked on a real message, not assumed |
| EMAIL-08 | SPF, DKIM, DMARC pass | Pending: owner, steps 3.5 and 4 | DKIM for Resend is in DNS; DMARC record not yet created |
| EMAIL-09 | No loops or duplicates | Pending until steps 1 and 3 are done | By design: one forwarding rule, one send per request |
| EMAIL-10 | Existing email keeps working | Pass today; repeat after step 1 | Adding MX and SPF at the root does not touch Resend's records (`send`, `resend._domainkey`) |

## 5. Release order and rollback

1. Owner: step 1 of the checklist, then EMAIL-03 passes.
2. Owner: authorize the merge of the pull request into `master` (this deploys production).
3. Check production: `/contact` and `/fr/contact` show the address and the office and nothing else; view-source of `/` contains no `gmail`, `tel:` or `wa.me`; send one real form request and confirm it arrives (EMAIL-04).
4. Owner: steps 3, 4 and 5 of the checklist.

**Rollback of the website:** in Vercel → Deployments, open `dpl_5Fcas5Fb6xuFYD6WonxdjNu9PSrd` (the current production, marked as a rollback candidate) → Promote / Instant Rollback. Then revert the merge commit on `master` so the next deployment does not bring the change back. This restores the old contact details, so use it only for a functional fault.

**Rollback of email:** delete the two MX records and the root TXT record (and `_dmarc` if added). The domain returns to "sending only". Remove the Gmail "Send mail as" entry and delete the `gmail-send-as` key in Resend.

## 6. Exposure that the website change does not remove

- **The GitHub repository is public.** Every commit carries its author's email address, and until this change the documents, README and tests named the private address and the phone number. This branch removes them from the current files, but **they remain in the repository's history**, which anyone can read. The owner approved making the repository private on 2026-12-17, subject to the verification below. Rewriting history is the alternative; it is destructive and was not done.
- For future commits, enable GitHub → Settings → Emails → "Keep my email addresses private" and set the local git address to the GitHub no-reply address. The commits of this branch already use it.
- Search engines and web archives may show the old pages for some time. After release, request re-indexing of `/contact` in Google Search Console once it is set up.
- Anyone who already received a reply from the private address knows it.

### Making the repository private: verification (2026-12-17)

**Finding: no blocker. Visibility has not been changed.**

| Question | Finding | Evidence |
|---|---|---|
| Will Vercel still deploy? | Yes, expected. For a private repository Vercel deploys a commit only if its author is a member of the Vercel team | The team's only member is its owner, linked to the GitHub account `seckbara23-cmyk`. GitHub attributes the commits checked on this branch and on `master` to that account, including those made with the no-reply address. Another private repository of the same account already deploys to production from Git on this Vercel team |
| Will commits by someone else deploy? | No, not until that person joins the Vercel team, which is a paid seat on Pro | Vercel documentation |
| Will the Vercel connection need to be redone? | Not documented as necessary. If pushes stop producing deployments, grant the Vercel GitHub App access to the repository | Vercel documentation |
| Will CI still run? | Yes. The workflow uses only standard actions and read access to its own repository | `.github/workflows/ci.yml` |
| What will CI cost? | Nothing at this volume. Private repositories use the GitHub Free allowance, about 2,000 Linux minutes a month, shared by all private repositories of the account | 28 runs since the workflow was created; the last eight took 10 to 43 seconds each |
| What is lost? | Nothing in use: no forks, no stars, no GitHub Pages, no branch protection or rulesets, and no link to the repository from the website | GitHub API, search of the served files |
| What does it not fix? | Copies already made by third parties, and the other public repositories of the account, whose commits may carry the same author address | — |

After the change, prove it: push one commit, then check that the CI run and the Vercel preview both succeed. To undo it, set the visibility back to Public in the same screen.
