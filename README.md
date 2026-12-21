<p align="center">
  <a href="https://benjaminb.xyz/articles/stampede"><img src="thumb.png" alt="What I found inside Stampede's platform" width="100%"></a>
</p>

<h1 align="center">What I found inside Stampede's platform</h1>

<p align="center">
  <a href="https://benjaminb.xyz/articles/stampede"><b>Read the article on benjaminb.xyz →</b></a>
  &nbsp;·&nbsp;
  <a href="https://benjamin-bloch.github.io/stampede-security-review/">GitHub Pages version</a>
</p>

<p align="center"><sub>Security · 21 December 2026 · Benjamin Bloch</sub></p>

---

**A good-faith security review of Stampede, the hospitality platform behind thousands of UK bars, pubs and clubs, found four access-control issues that a free trial account could reach — including a platform-wide staff directory with password hashes and the guest records of other venues.**

*Benjamin Bloch · published 21 December 2026, 01:57 UTC · security*

> **Summary**
> - A single search endpoint returned **12,814 staff accounts across 6,542 companies**, with each account's password hash.
> - Re-parenting a venue to the trial organisation exposed **156,487 guest Wi-Fi visits and 75,356 email addresses across 8 venues**.
> - A loyalty lookup and a guest Wi-Fi endpoint each confirmed, one email at a time, whether an address belonged to a member or a guest.
> - **Reported 20 Dec 2026 · Fixed · Data deleted 21 Dec 2026.**

This was a read-only review. No data was changed or damaged, nothing was hidden, and I reported what I found to Stampede the same day. Below is what the platform is, how a trial account reached the data, the four findings, and the exchange that followed.

## What Stampede is

Stampede is a UK hospitality platform most people have never heard of but have probably used without noticing. It runs the guest Wi-Fi, the loyalty cards, the sign-up forms and much of the back-office for bars, pubs and clubs across the country. Its website lists more than 6,500 companies as customers.

For a venue, Stampede holds a lot: the staff who log in to the dashboard, every guest who has connected to the Wi-Fi, loyalty members, and the profiles built from sign-up forms. That makes the platform a single store of customer and staff data for a large number of independent businesses at once.

## How I got in

There is no flaw in the front door. Stampede's customer API has a public trial sign-up: provide an email and a password, and it creates a "trial organisation" and returns an access token. This is the ordinary first step for any new customer.

The token came back with the scope `ALL:ALL`. A token is the digital pass an API hands out after sign-up, and its scope defines what that pass is allowed to do; `ALL:ALL` is as broad as a scope gets. The issue was not the scope itself but what sat behind it: several endpoints treated a valid token as proof of access without also checking that the requested data belonged to the caller. Where that second check was missing, a trial token could read or change data that belonged to other organisations rather than only its own.

## The four findings

### 1. A platform-wide staff directory

`GET /members/search?search=@`

This endpoint is meant to search an organisation's own staff accounts. With `@` as the search term it returned every account on the platform, not only the trial organisation's:

- **12,814 accounts across 6,542 companies**
- name, email, role, phone country, sign-up date and last login
- **the password hash** for each account

Of those hashes, about **11,000 were unsalted SHA-1**, a scheme that offers little protection once a hash is obtained; about **1,400 were bcrypt**; a couple of dozen used other formats; and roughly **233 accounts had no password hash stored at all**. Using a standard word list, **1,751 of the SHA-1 passwords resolved in about eight minutes**.

A password hash is a scrambled form of the password. A modern, salted scheme such as bcrypt is deliberately slow and costly to reverse; unsalted SHA-1 can be checked against lists of common passwords in bulk, which is why so many resolved so quickly. Because people reuse passwords, a recovered staff password can open accounts well beyond Stampede.

### 2. Moving a venue

`PUT /organisations/{org}/children`

Stampede lets an organisation move a venue into its own account with one call. The request carries the venue's serial number and `originalOrgId` — the organisation it is being moved from. **The source organisation was not checked**, so a trial organisation could name any serial and any source ID and take ownership of that venue.

With a venue re-parented, its guest Wi-Fi history was readable:

`GET /v2/venues/{serial}/wifi/sessions?limit=100`

- **156,487 visits**
- **75,356 email addresses**
- names, device model and MAC address, and visit times
- across **8 venues**

The largest single venue held **16,954 visits from 8,044 different email addresses**. Guest Wi-Fi history is a record of who was in a venue and when, tied to an email address and a device. Held across eight venues at once, it is exactly the kind of data a venue is trusted to keep to itself.

### 3. A member-lookup oracle

`GET https://loyalty.prd.stampede.ai/v1/loyalty-schemes/{scheme}/user-profile/{email}`

This endpoint required no login. Given an email address, it returned a **380-byte JSON body** when the person was a member of the scheme and an empty `200` when they were not. The difference turned it into an open check for whether any given email belonged to a loyalty scheme — **4,392 members** for the one scheme I checked. Confirmed membership is modest on its own, but at scale it lets anyone test a list of emails against a venue's customer base without logging in.

### 4. A guest-profile oracle

`POST https://morpheus.prd.stampede.ai/nearly/{serial}/register`

The guest Wi-Fi sign-up endpoint was also open. Posting an email address returned the stored guest profile for anyone who had previously signed up — name, masked phone, postcode, birth month and year, location pin and the date they joined. Any email address could be tested, one at a time. Unlike the member check, this returned real profile fields, so a single correct guess exposed a named person's details.

## What I did, and what Stampede said

I reported the findings to Stampede the same day, 20 December, with the detail of each endpoint.

According to Stampede, they investigated the activity from 01:32 UTC on 20 December, disabled the accounts involved, and said the issues involved had been fixed. They asked me to stop testing, describe what I had found and where the data was, delete it, and not contact their customers, and said they do not run a bug bounty. They asked that all further communication go to one named person. They referred to the Computer Misuse Act 1990 and said they would report the matter to Police Scotland if I had not complied by 17:00 on Tuesday 22 December 2026.

I confirmed that access had stopped, described what I had found, and deleted everything — the account list, the guest session records and the saved API responses — at **01:09 on 21 December**. I confirmed the deletion in writing.

### What Stampede asked for

The reply was specific about who should hear from me. "Do not contact our customers or their guests about this again," it said. "All further communication must come to me." It also asked that the data itself not be sent to Stampede — "A written description is all we need."

That mattered, because it left the only line to roughly 6,500 venues in Stampede's hands. As of publication — **01:57 UTC on 21 December 2026** — Stampede has not contacted its customers about the incident: no notice has gone to the venues whose data was in its care. Its customers learned about it here.

## What happens next

The issues are fixed, according to Stampede, and the data is gone. The question that remains is how they arose.

An established platform — thousands of venues, a sales team, and a central role in its customers' day-to-day business — had a directory endpoint that returned the whole staff table with password hashes, and a venue-move call that trusted an unchecked ID. Neither is a subtle bug. Both are the kind of thing a single test should catch. In practice, any API endpoint should be able to answer three questions before it ships:

1. Does this endpoint return only the caller's own organisation's data?
2. Can the caller change something that is not theirs?
3. Does this response include anything, such as a password hash, that should never leave the server?

I have asked Stampede how they check for issues like these going forward, and I would still like to know. If you are a Stampede customer, these are worth asking before assuming your data was unaffected:

1. Was my venue's data read — the guest Wi-Fi sessions, and the member check?
2. Is the fix complete, or was the venue-move call simply switched off for now?
3. Are the password hashes being moved to a modern scheme, and are staff being required to reset their passwords?
4. Has Stampede tested that the member search, the venue endpoints and the loyalty lookup are now scoped to the caller's organisation?

## Timeline

| When (UTC) | What |
|---|---|
| 20 Dec, 01:32 | First trial account created; staff directory retrieved |
| 20 Dec, ~03:00–06:00 | Venue re-parented; Wi-Fi sessions, loyalty and guest lookups checked |
| 20 Dec, daytime | Findings reported to Stampede |
| 20 Dec, 18:06 | Second look under new accounts |
| 20 Dec | Stampede reply: accounts disabled, issues fixed, deletion requested |
| 21 Dec, 01:09 | All data deleted, confirmed in writing |
| 21 Dec, 01:57 | This article published |

*No venue or guest is named in this post, and no personal data appears in it. I have kept a written description of the findings, not the data itself.*
