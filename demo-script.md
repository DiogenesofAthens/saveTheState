# Save the State — Demo Script

**URL:** https://save-the-state.vercel.app
**Time:** ~10 minutes
**Audience:** County staff / elected officials

---

## Before You Start

- Open the URL in Chrome, full-screen
- No login needed, no wallet, nothing to install
- The **Demo Mode** toggle is in the top-right — leave it **off** for a natural walkthrough; flip it **on** if you want the guided step cards
- This is a prototype: records are kept in a database and the blockchain isn't connected. Covenants added during a demo are temporary and can disappear when the server restarts

---

## Scene 1 — First Impression (30 sec)

**What they see:** Deep navy header, map of Marin County covered in colored dots.

> "This is a prototype Parcel Covenant Registry, shown with sample Marin County parcels. Every dot on this map is a parcel. Blue means there are active covenants on record. Amber means something has been flagged for administrative review."

**Click:** The `ⓘ` icon in the top-right header.

> "The registry is built to record each covenant on a public blockchain, so once something is written, not even the county can alter it. In this demo, the records are in a database; the blockchain isn't connected."

**Click anywhere** to close the tooltip.

---

## Scene 2 — Browse All (1 min)

**Click:** **"Browse All"** in the top navbar (sliders icon, left side of the header controls).

**What they see:** A panel slides in from the left. Header reads "Browse Parcels." Below it: a search input, then two rows of filter chips — **Covenant Type** (Conservation Easement, Water Rights Covenant, Transit Corridor Restriction, Housing Density Floor, Infrastructure Easement) and **Owner Type & Status** (Residential, Commercial, Industrial, Flagged, Has Covenants). Below the filters: a scrollable list of all 50 parcels, each row showing the APN, address, covenant count, and a colored dot.

> "This is the full registry — every parcel in the county, right here in one panel. Staff can filter without having to hunt around the map."

**Click** the **"Conservation Easement"** chip.

> "Filter to just the parcels with conservation easements. Results narrow instantly."

**Click** the chip again to deselect it. Then **click** **"Has Covenants"**.

> "Or just show everything that has any covenant on record."

**Click** the **X** in the panel header to close Browse All. The map returns to full view.

---

## Scene 3 — Search (30 sec)

**Click:** The search box in the **top-left corner of the map** (overlaid on the map, not in the navbar).

**Type:** `4th St`

> "For quick lookups, the map search finds by address or APN in real time."

**Click** one of the blue results that appears in the dropdown. The right panel slides in.

---

## Scene 4 — Parcel Detail Panel (1.5 min)

**What they see:** Right panel slides in from the right. Dark navy header shows the APN in large bold type, address below it. Below that: a colored badge (Residential/Commercial), zone, acreage. Then three stat boxes: Total Covenants / Active / Flagged.

> "This is the full record for that parcel. APN, address, zoning, acreage — all the standard assessor fields. And here you can see the covenants at a glance."

Point at the stat boxes.

> "One active covenant, zero flagged. Let's look at it."

**Scroll down** in the right panel to see the covenant card. Each card shows the covenant type, a legal summary, date, and a hash.

> "Each covenant has a cryptographic fingerprint — that hash at the bottom. If the text is changed later, the fingerprint no longer matches."

**Close** the panel by clicking the `×` in the panel's top-right corner.

---

## Scene 5 — The Flagged Parcel (1 min)

**Click:** **"Browse All"** in the navbar again.

**Click:** The **"Flagged"** chip (amber color).

> "Say you want to find everything flagged for review. One click. No hunting the map for amber dots."

**What they see:** The result list immediately narrows to the 3 flagged parcels.

**Click** one of those parcels in the list.

**What they see:** The Browse All panel closes, the parcel detail panel slides in from the right. Below the stat boxes there is an amber warning banner: *"X covenant(s) on this parcel are flagged for administrative review."*

> "This parcel has something flagged. Maybe the covenant terms are under dispute, maybe there's a pending review. The flag surfaces it immediately — on the map and in the browse panel — so staff don't miss it."

---

## Scene 6 — Submit, Approve and Record a Covenant (2 min)

Stay on any open parcel panel (or click any dot to open one).

**Click:** The **"Submit Covenant" button** — dark navy, top-right of the Covenant Records section, with a `+` icon.

**What they see:** A dialog opens over a blurred background. Header shows "Covenant Intake Review" with the APN and address. The submission form is on the left; the review queue is on the right.

> "This is where a department submits a covenant, and where a county clerk reviews and records it."

**Click** the **"Covenant Type" dropdown** and select **"Conservation Easement"** (or any type).

> "We have five common covenant types pre-loaded — density floors, transit corridor restrictions, water rights, easements."

**Click** the **large text area** labeled "Plain-English Summary" and type:

> `Property owner agrees to maintain natural riparian buffer of 50 feet from all creek centerlines. No impervious surface permitted within buffer zone.`

> "Staff writes it in plain language. No legal Latin required."

Optionally **click** the Legal Reference field and type: `CA Fish & Game Code §1600`

Optionally attach the source document. The server keeps its name, size and fingerprint.

**Click:** **"Submit for Clerk Review"** (bottom of the form). The submission appears in the Review Queue on the right.

**Click:** the green **"Approve"** button in the Clerk Review card.

> "This is the key part — nothing is recorded until a clerk approves it. The registry is designed so the original entry is then permanent. Deactivation is possible if a covenant lapses, but the original record stays in the audit trail."

**Click:** **"Record to Secure Registry"** (dark navy button below Approve and Reject). It will spin briefly.

**What they see:** Green checkmark screen, "Submission Recorded," showing the Document Hash and the time it was recorded. It says that in this demo the record is kept in a database.

> "Done. That covenant is in the registry. The document hash is its fingerprint. With the blockchain connected, this screen would also show a transaction hash that anyone could verify independently."

**Click:** **"View Updated Record"** to dismiss the modal. The new covenant now appears at the top of the parcel's covenant list.

---

## Scene 7 — Audit Trail + PDF Export (1.5 min)

Still on the same parcel panel.

**Click:** **"View Audit Trail"** — the full-width button at the very bottom of the panel, with a clock icon and "Full history" label on the right.

**What they see:** Panel header changes to "Audit Trail." In the top-right of the header, next to the close button, there is a small **"Export PDF"** button (download icon). Below the header: a blue shield notice reads *"In this demo, these entries are kept in a database. This is the history for [address]."* Below that, a vertical timeline, newest first.

> "This is the complete history of this parcel — going back to when it was first registered. Every submission, approval, covenant added and deactivation, with a timestamp for each."

Point at the timeline entries.

> "Parcel Registered at the bottom. Conservation Easement submitted, approved and added just now. In production, this is what you'd hand to a title company or an attorney."

**Click:** **"Export PDF"** (top-right of the Audit Trail header).

**What they see:** A PDF downloads immediately. Open it. It has a branded navy header — "Save the State / Parcel Covenant Registry" — the APN and address, its record status ("Registry Record (off-chain)" in this demo), every covenant with its hash, the full audit trail, and a footer noting it is a prototype built to record covenants on a public blockchain.

> "This is the kind of document you'd hand to a title company or an attorney. Generated directly from the registry — no copy-paste, no manual formatting."

**Click** the `←` back arrow to return to the parcel detail.

---

## Scene 8 — Close Out (30 sec)

**Click** the `×` to close the parcel panel. Map returns to full view.

> "The map updates as soon as a covenant is recorded. If we'd added that covenant to a parcel that had none before, its dot would now be blue. In production, every clerk in the county would work from the same map."

Optional — **flip on Demo Mode** in the top-right toggle to show the guided step cards, if anyone wants to explore on their own afterward.

---

## Q&A Talking Points

| Question | Answer |
|---|---|
| "Who can add covenants?" | In this demo, anyone; there is no login. Production would use role-based auth tied to county SSO |
| "What if we need to remove a covenant?" | Deactivation removes it from active display but the original entry stays in the audit trail |
| "Can we filter by covenant type or owner type?" | Yes — the Browse All panel has filter chips for covenant type, owner type, flagged status, and has-covenants |
| "Can we get a record to send to a title company?" | Yes — Export PDF from the Audit Trail panel generates a formatted document with all covenants and the full audit history |
| "Does this replace our existing database?" | No — it's designed to sit on top, with the blockchain as the verification layer. In this demo, only the database is running |
| "What does it cost to record?" | Nothing in this demo, because the blockchain isn't connected. It's built for Base, where a transaction typically costs a few cents or less |
| "Is the data public?" | It's designed to be public-read, write-restricted, the same model as a county recorder's office. This demo doesn't restrict writes yet |
