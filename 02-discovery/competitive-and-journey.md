# Future State Journey: Diego, Delivery Driver

**Persona:** Delivery driver
**Goal:** Mark each stop delivered quickly, with one hand free, and keep moving.
**Friction today:** At a rainy doorstep with a package in one hand, he taps through three screens to mark a delivery. He texts his dispatcher instead, so the system of record never sees the event.
**Strategy:** Restore trust in the app as the system of record by designing around the driver.
**Value proposition:** The app must support the business and increase insights.

```mermaid
flowchart LR
  A["1. Arrive<br/>Stop is ready"] --> B["2. Deliver<br/>One-tap complete"]
  B --> C["3. Confirm<br/>Auto-sync and proof"]
  C --> D["4. Move On<br/>Board is current"]
```

## The 4 Stages

### 1. Arrive at the stop
- **User Action:** Pulls up; the app shows the current stop and a large Deliver button. -> Zero menu hunting.
- **Internal State:** Confident, hands full, focused on the package. -> Attention stays on the delivery.
- **Pain Point Addressed:** Core actions buried 2-3 levels deep (BUG-2079). -> Home screen leads with the next stop.

### 2. Complete the delivery
- **User Action:** Taps one large button, one-handed, in the rain. -> Delivery recorded in about two seconds.
- **Internal State:** Relieved; the app keeps up with the pace of the work. -> Texting no longer feels necessary.
- **Pain Point Addressed:** Three taps across three screens (BUG-2055). -> Single-tap completion replaces the text.

### 3. Confirm and sync
- **User Action:** Photo and status upload in the background, with a visible success tick. -> No retakes, no doubt.
- **Internal State:** Trusts that the delivery counted. -> No need to message the dispatcher.
- **Pain Point Addressed:** Silent upload failures, no retry (BUG-2061). -> Queued retry and clear confirmation.

### 4. Move on to the next stop
- **User Action:** Drives on while the dispatcher board updates automatically. -> Real-time status, no manual re-entry.
- **Internal State:** In control; the app is a tool, not a burden. -> Adoption becomes habit.
- **Pain Point Addressed:** Stale dashboard statuses (BUG-2072, UXR-09). -> Executives get accurate, timely data.

## 3 Competitive Advantages over the Manual Workaround
1. **Speed:** One tap beats composing a text -> faster stops, less time in the rain.
2. **Verified record:** Timestamp, location and photo attach automatically -> audit-ready compliance.
3. **Live insight:** Status reaches dispatch and executive reporting instantly -> better decisions, no re-keying.

## Notes
- Evidence base: UXR-01, UXR-09, UXR-12, BUG-2055, BUG-2061, BUG-2072, BUG-2079.
- Stages 1 and 4 are inferred design choices. The research directly supports only the 3-tap and stale-status pain points.
- The original strategy wording ("brand authority, curation and restoration") was adapted to this initiative.
