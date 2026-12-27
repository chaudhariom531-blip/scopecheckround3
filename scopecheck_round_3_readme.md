# ScopeCheck — Project Clarity (Round 3)

**Team Cognito · JSPM RSCOE**  
*Sanyog Ghayal (Frontend) · Om Chaudhari (Backend) · Ishant Shitole (AI Features) · Gaurav Mane (Research)*

ScopeCheck turns raw, messy client messages into **verified, editable, and versioned project briefs**—ensuring zero silent assumptions before a single line of code is written.

---

## ✨ What's New in Round 3 (Judge-Requested Improvements)

While preserving **100% of our Round 2 UI/UX** (dark glassmorphic `#060913` aesthetic, Aurora background, Fraunces / Plus Jakarta Sans / JetBrains Mono typography, and single-file React architecture), Round 3 adds three major workflow upgrades:

### 1. Requirement Evidence & Traceability
- **Source-to-Requirement Linking:** Every extracted requirement links directly to the exact phrase in the **Original Client Request** panel. Clicking a card highlights its quote; clicking a highlighted quote selects the card.
- **Inline Editing & Live Re-Verification:** Every `RequirementCard` now includes an **Edit** mode (title, summary, category, and exact source quote). Saving automatically runs `verifyRequirementQuotes()`—if a quote doesn't match the original text verbatim, it is flagged as **Unverified quote** and downgraded from `Confirmed` to `Needs Confirmation`.
- **Timestamped Manual Confirmation:** Reviewers can manually confirm unresolved requirements with an automatic timestamped audit note (e.g., *Confirmed manually by freelancer at 12:34 PM*).

### 2. Collaborative Clarification & Approval Workflow
- **Freelancer / Client Role Switcher:** Inside the **Questions** tab (and the shared **Client Clarification Form**), users can switch between **Freelancer** and **Client** roles to post **threaded replies** directly under each open question.
- **Explicit Conflict Resolution:** Conflicting requirements keep **Side A** and **Side B** quotes visible side-by-side, now with one-click **`Resolve: Side A`** and **`Resolve: Side B`** buttons that log the decision and timestamp.
- **Versioned Brief Approval Gate (`v1.0`, `v1.1`, ...):** Approving the brief in the **Brief Editor** locks a versioned baseline snapshot (`baseline_snapshot`) and records every approval in the **Version History** log (version tag, approver name, clarity score, timestamp, and summary).

### 3. Scope-Change Tracking & Impact Summary
- **Post-Approval Baseline Diffing:** Once a brief is approved (`v1.0`), adding a new requirement (`+ Add Requirement`) or editing an existing one automatically detects the delta in the new **`Scope Changes`** tab.
- **Transparent, Editable Impact Rules:** Users can inspect and adjust the exact math formulas in real time:
  - Currency toggle (**`₹` / `$`**)
  - Hourly rate
  - Hours per new requirement & hours per modified requirement
  - Buffer percentage (%)
  - Productive hours per day
- **Live Delta Cards & User Confirmation:** Shows **`+Deliverables`**, **`+Est. Hours`**, **`+Timeline Days`**, and **`+Cost Delta`**. Every detected change requires an explicit **User Confirmation checkbox** before **`Approve Scope Change & Lock vNext`** creates a new brief version.
- **One-Click Demo Simulation:** Includes a **`Simulate Client Scope Change`** button that locks `v1.0` (if not already locked) and injects a realistic post-approval client request (*Online Cake Pre-Order & WhatsApp Alert*).

---

## Core Features (Carried Over from Round 2)
- **5 Provenance States:** `Confirmed`, `Ambiguous`, `Conflicting`, `Missing`, and `Needs Confirmation`—always paired with distinct colors, icons, and labels.
- **Clarity Score Meter:** Weighted real-time score updating as requirements are verified, resolved, or confirmed.
- **Vague-Answer Detection:** Submitting vague replies like `"soon"` triggers a single follow-up clarification prompt (`1/1`).
- **Shareable Client Portal:** Read-only link preview (`Share with Client` modal) allowing clients to answer open questions without an account.
- **Markdown Export:** Download the versioned brief as a formatted `.md` file directly from the **Brief Editor**.
- **Sample Projects Included:** *Sweet Crumb Bakery Website* and *Paws & Co. Booking Portal*.

---

## Quick Demo Walkthrough for Judges

1. Open `index.html` in any modern browser (no build step or backend required).
2. Click **Try the bakery demo** to enter the *Sweet Crumb Bakery Website* workspace.
3. **Test Traceability:** In **Requirements & Source**, click **Edit** on any card, modify the `Exact source quote`, and click **Save & Verify Quote** to see live quote verification.
4. **Test Conflict Resolution:** On the *Launch timing vs. photo readiness* card, click **Resolve: Side A** or **Resolve: Side B**.
5. **Test Collaboration:** Open the **Questions** tab, toggle between **Freelancer** and **Client**, and post a threaded reply.
6. **Test Versioned Approval:** Open the **Brief Editor** tab and click **Approve Brief (v1.0)**.
7. **Test Scope-Change Impact:** Open the **Scope Changes** tab, click **Simulate Client Scope Change**, tweak the **Transparent Impact Rules** (`₹`/`$`, rate, buffer %), check the confirmation box, and click **Approve Scope Change & Lock vNext**.

---

## Running Locally

`index.html` is a completely self-contained single-file web application using React 18 (UMD), Tailwind CSS (CDN), and Babel Standalone (`@babel/standalone@7.24.7` with classic JSX pragma).

- **Option 1:** Double-click `index.html` to open it directly in Chrome, Edge, Firefox, or Safari.
- **Option 2:** Serve it with VS Code Live Server or `python -m http.server 8000` and visit `http://localhost:8000`.

*Note: An internet connection is needed on first load to fetch the CDN scripts (React, Babel, Tailwind) and Google Fonts.*