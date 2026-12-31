# OSINT Investigation Report — Alias "DarkWebX" (Revised)

**Analyst:** Khaled Ahmed Adam
**Original investigation:** 19 September 2025 (Sprints × Microsoft Summer Camp, OSINT module, Project 2)
**Revised:** 31 December 2026 — same evidence, corrected conclusions

## Executive summary

This report documents an open-source investigation of the alias **DarkWebX** using only publicly available sources. Username enumeration found the exact handle registered on **37 platforms**. No publicly exposed email address and no IP address could be linked to the alias. The central analytical correction in this revision: **a shared username is not proof of a single person.** DarkWebX is a widely reused handle, so the 37 accounts cannot be attributed to one subject without further corroboration (shared photos, writing style, linked accounts, timestamps, or self-references).

## Methodology

- **Sherlock** — username enumeration across social platforms and websites (Kali Linux).
- **theHarvester / Google Dorking** — search for publicly exposed email addresses and indexed material tied to the alias.
- **Have I Been Pwned** — breach check on candidate email addresses (bonus task).
- **Forum/log search** — look for posted server logs or headers containing IP addresses linked to the alias.

## Findings

### 1. Username footprint — 37 platforms

Sherlock detected the exact username `DarkWebX` on 37 sites, including GitHub, GitLab (GNOME), Instagram, Reddit, YouTube, Threads, Spotify, HackerEarth, HackenProof, Hugging Face, Roblox, Scratch, and Tumblr. Full list preserved in `DarkWebX.txt` from the original submission.

**Assessment:** This shows the handle is popular and widely reused. Without corroborating links between accounts, these must be treated as *candidate* accounts belonging to potentially many different people — not as one person's digital footprint. Activity/dormancy and identity linkage were not established in the original run and remain open validation steps.

### 2. Email addresses — none discovered

theHarvester and Google Dorking found **no publicly exposed email address** tied to the alias. Two addresses were hypothesised for the breach-check exercise only: `darkwebx@protonmail.com` and `DarkWebX@gmail.com`. Neither was discovered through evidence, so neither can be attributed to any DarkWebX account holder.

### 3. Breach check — on hypothesised addresses only

- `darkwebx@protonmail.com` — not found in any recorded breach.
- `DarkWebX@gmail.com` — found in the Canva breach (May 2019), which exposed emails, names, usernames, geographic locations, and passwords.

**Assessment:** Because the Gmail address was hypothesised rather than discovered, the Canva result is **not evidence about the alias or any account holder**. It only demonstrates the breach-check workflow.

### 4. IP addresses — none found

No IP address linked to the alias was found in public forum posts, leaked logs, or indexed material. **Assessment:** Absence from public sources is not proof of operational-security skill; it only means no IP was publicly discoverable with these methods.

## Conclusion

The alias DarkWebX has a broad but **unattributed** username footprint (37 platforms). No email, IP, or identity linkage could be established from public sources, and the breach finding rests on a hypothesised address, so it cannot be used for attribution. The honest result of this investigation is a validated starting point — a candidate account list — plus a clear statement of what is *not* proven. Future work would manually validate a shortlist of accounts for linkage signals before drawing any conclusion about a single subject.

## Skills demonstrated

Username enumeration (Sherlock), email/domain OSINT (theHarvester), Google Dorking, breach-data checking (Have I Been Pwned), structured reporting, and — in this revision — attribution discipline: separating observed facts from hypotheses.
