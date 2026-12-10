# B6 & B1, Simplified PRD (RouteLogic)

**Author:** Me · **Status:** Draft · **Target:** High-Fidelity Prototype · **Persona:** Diego the driver

## 1. The Big Picture
- **Vision:** Every delivery recorded in the moment to build the drivers trust
- **Press release:** RouteLogic today announced Velocity, a set of improvements that make the app the fastest place for frontline teams to record their work. Drivers had been texting dispatchers to confirm deliveries because the app was too slow to use at the doorstep, which left dispatch boards stale and compliance data incomplete. Velocity's first release adds **Driver Alert Notifications**, which push route changes and compliance flags to drivers as they happen, and a **One-Click Compliance Checklist**, which replaces a lengthy compliance step with a smart pre-filled form.


"I used to text my dispatcher because the app took too long. Now it keeps up with me," said Diego, a delivery driver.  Velocity launches as a four-week pilot with three accounts, with a wider release in weeks 5-8. Success will be measured by the In-App Delivery Completion Rate, while core features such as the Dispatch Board, Route Optimizer and Compliance Checklist stay as widely used as today.
- **Success metric:** In-App Delivery Completion Rate
- **Guardrail:** Core Feature Daily Active Use (Dispatch Board, Route Optimizer, Compliance Checklist)

## 2. The Details
### User stories
- As a driver i would like one click compliance checks to be possible
- As a driver i would like alerts or notifications if my route needs to be changed and the reason why
- As a delivery driver, I want a push alert when my route or a compliance flag changes, so that I don't drive a stale route.
- As a delivery driver, I want a pre-filled compliance checklist I can submit in one tap, so that I save the 14.6-minute step.
### Screens to build
- Build a new compliancy check screen or revamp the existing one to support the above user story
- Build an alerts notification screen and a route management screen attached to this
### Functional requirements
- **B6 · Driver Alert Notifications**
- - **FR-1:** The system shall push a notification to the driver when a route is changed or a compliance flag is raised.
- - **FR-2:** Notifications shall arrive within [X] seconds, state what changed, and open the affected stop on tap.
- - **FR-3:** Notifications shall queue and deliver when connectivity returns.
- - **FR-4:** The driver shall be able to acknowledge a change, and the dispatcher board shall show "sent" and "received."
- **B1 · One-Click Compliance Checklist**
- - **FR-5:** The system shall pre-fill known checklist fields (stop, time, location, driver), which the driver can edit.
- - **FR-6:** The driver shall submit the checklist with a single tap and see a success confirmation, or a "queued" state with automatic retry if offline.
- - **FR-7:** Each submission shall be stored with timestamp, driver and stop, and appear in manager reporting without re-entry.
- **Cross-cutting**
- - **FR-8:** The system shall log in-app delivery marking (Primary Metric) and daily use of Dispatch Board, Route Optimizer and Compliance Checklist (guardrail).
### Smart behaviors (Situation → Outcome)
- **B6 · Driver Alert Notifications**
- - **Prioritise alerts:** Route changes interrupt immediately. Minor flags are batched, so drivers aren't flooded.
- - **Suppress duplicates:** If a route changes twice in quick succession, send only the latest.
- - **Auto-open the stop:** Tapping the alert lands on the changed stop, not the home screen.
- - **Escalate if unseen:** If a change isn't acknowledged within [X] minutes, notify the dispatcher.
- - **Queue offline:** Alerts are held and delivered when signal returns.
- **B1 · One-Click Compliance Checklist**
- - **Pre-fill from context:** Stop, time, location and driver are filled automatically.
- - **Remember answers:** Repeat answers for the same site or stop type are suggested.
- - **Flag only exceptions:** Items that look unusual are highlighted, so routine ones need no attention.
- - **Auto-save and retry:** Drafts are saved. Failed submissions retry silently and show "queued."
- - **Timestamp and geotag:** Added automatically, with no typing.
- **Cross-cutting**
- - **Adapt to signal:** The app switches to offline mode without the driver doing anything.
- - **Track the metrics:** Delivery marked in-app and core feature use are logged automatically.
### Technical constraints
- - **No backend or APIs:** Use hardcoded mock data (routes, stops, checklist fields).
- - **No database or persistence:** State lives in `useState` only, and a refresh resets it.
- - **No real push notifications:** Simulate alerts with an in-app banner or a timed trigger.
- - **No real offline or retry logic:** Show the "queued" state as a static or toggled screen.
- - **No authentication or roles:** Use a fixed demo driver and dispatcher.
- - **No real AI or pre-fill engine:** Pre-filled values are hardcoded.
- - **No analytics or metric logging:** Use a visible counter or placeholder instead.
- - **No integrations:** Skip dispatch systems, SMS and WhatsApp.
- - **No extra screens:** Skip B2, B3, B4, B5, B7, B8, B9 and B10.
- - **No state libraries or routing frameworks:** Use simple screen switching.

## 3. The Logistics
### Features out
- B4
- B7
- B8
### Edge cases & safety guard
- **Driver Alert Notifications**
- - **No signal:** Alert queues and delivers on reconnect, flagged as "delayed."
- - **Notifications disabled or app killed:** Fall back to an in-app banner on next open, and show an alert on the dispatcher board.
- - **Rapid repeat changes:** Show only the latest route, with a "changed [N] times" note.
- - **Change arrives mid-delivery:** Don't interrupt the active action, and show it after.
- - **Driver already past the changed stop:** Mark it as stale and ask the dispatcher to confirm.
- - **Unacknowledged alert:** Escalate to the dispatcher after [X] minutes.
- **One-Click Compliance Checklist**
- - **Missing or wrong pre-fill data (e.g. GPS drift up to 200 m, BUG-2085):** Leave the field blank and flagged, not guessed.
- - **Submit fails or signal drops:** Save locally, show "queued," retry, and never show false success.
- - **Double tap or duplicate submission:** Accept once only.
- - **App crash mid-form:** Restore the draft on reopen (BUG-2031).
- - **Required item unchecked:** Block submit and point to the missing item.
- - **Photo upload fails (~35%, BUG-2061):** Retry queue with visible status.
- ### Must NEVER
- - **Never show "submitted" or "received" unless it actually succeeded.**
- - **Never submit or auto-confirm a compliance item without the driver's action.**
- - **Never overwrite a driver's edit with auto-fill.**
- - **Never lose a draft or queued submission silently.**
- - **Never alert while the driver is mid-action in a way that blocks marking delivered.**
- - **Never remove or move the Dispatch Board, Route Optimizer or Compliance Checklist entry points** (guardrail).
- - **Never record a compliance record without timestamp, driver and stop.**
- - **Never make an unlabelled guess:** auto-filled values must be visibly marked and editable.
- - **Never send duplicate or contradictory alerts.**
### Decision log
- 1. **Cut B4, B7 and B8.**
- - B4 Mobile-First Coordinator Dashboard: very high effort.
- - B7 Contextual AI ETA Display: low value (11% driver adoption).
- - B8 Fleet Analytics Manager View: very high effort, low value.
- 2. **Pilot only B1 and B6** (4 weeks, 3 accounts), and defer B2, B3, B5, B9 and B10.
- - B2 goes to Next (weeks 5-8).
- - B3, B5, B9 and B10 go to Later (backlog).
### Evals
- Guardrails suggested already
- in app completion rate

## MoSCoW scope
- **Must:** B6; B1
- **Should:** B2
- **Could:** B3; B5; B9; B10
- **Won't (now):** B4; B7; B8

---
**Builder hook:** Build a working prototype based on this PRD. Use the User Story as the core flow, Functional Requirements as build constraints, and prioritize speed and clarity over visual complexity.
