# Hypothesis & Success Metrics (Module 3)

## Pre-work · Hypothesis check
- **Role , who you are solving for (from M2):** Delivery driver
- **Goal , what this user is ultimately trying to achieve:** Mark each stop delivered quickly, with one hand free, and keep moving
- **Friction / moment of misery , the specific pain blocking their goal:** At a rainy doorstep with a package in one hand, he taps through three screens to mark a delivery. He texts his dispatcher instead, so the system of record never sees the event
- **Current workaround , the external tool or manual process they rely on (M2):** - **SMS/text message to the dispatcher** (UXR-01), the primary bypass for marking a delivery.
- **Phone calls to the office** when the app fails (UXR-03, Elena), a related driver behavior.
- **Paper manifest** as a "just in case" backup (UXR-12; 5 of 7 drivers).
- **Route screenshots** (UXR-06) and the team **WhatsApp group** (UXR-02) are used by other roles.
- **Problem Hook , your one-sentence framing of the business crisis (M1):** Higher usage of the app to ensure all front line colleagues are using the same app and for the same purpose, but to also ensure compliance and reporting functionality on an executive level
- **Value Proposition , the outcome your initiative promised to deliver (M1):** For the company it is vital this app is used to support the business and increase insights

## Read your data snapshots
- **Does the funnel data confirm your M2 friction point, or does it tell a different story? Note where the numbers align with the qualitative pain you found and where they diverge.:** _(not filled in)_
- **Do the retention patterns align with the workaround your M2 persona used to find content? Note what the Mo. 0→1 drop suggests about the onboarding experience your persona described as frustrating.:** _(not filled in)_
- **Does the LTV gap and the content mix (61% trending for Wanderers) confirm the moment of misery your persona described? Note which segment your persona is in and whether the data confirms their pain.:** _(not filled in)_
- **Does the low adoption confirm your persona is burdened by tools they don’t use? Note whether the low scheduling adoption (42%) for coordinators matches your M2 moment of misery.:** Yes it matches
- **Does the workflow data match the manual process or hack you documented in M2? Note whether the specific drop-offs or time gaps explain why your persona avoids the digital tool.:** The persona avoids the digital tool because it takes more time VS the benchmark time and this is portrayed via whats in reality to back this up
- **Look at the CSAT heatmap. Which specific cell most directly maps to your persona’s friction? Note how the NPS trend justifies the urgency of your M1 Problem Hook.:** Compliance section is the trend that justifies the M1 problem hook

## Step 3 · Craft your hypothesis
- **Qualitative evidence (from M2) , quote the specific friction / moment of misery for your persona:** At the doorstep, hands full, he faces a three-screen flow just to say "delivered," and abandons the app for a text.
- **Quantitative evidence (from M3) , name the metric or data point that confirms the pain; cite the number:** Log compliance checks
- **Persona , role, goal, and the friction you confirmed in the reconciliation steps:** - **Role:** A three-year delivery driver who completes stops on foot, often in poor weather.
- **Goal:** Mark each stop delivered quickly, with one hand free, and keep moving.
- **Friction (confirmed):** The "Mark delivered" flow takes 3 taps across 3 screens (UXR-01, BUG-2055). He texts his dispatcher instead, so the system of record never sees the event.
- **Problem you are solving , one sentence describing the specific friction this initiative removes:** Drivers like Diego must tap through three screens to mark a stop delivered, so they text their dispatcher instead and the delivery never reaches the system of record that executive reporting depends on.
- **Strategic outcome , what behaviour change do you expect, and how does it map to retention / revenue / churn?:** Retention - Frontline uses the app for its core job, so daily active use rises and the parallel channels shrink.
Revenue - Complete delivery data makes the admin reporting that customers bought actually reliable, which protects renewals
Churn - A trusted, current board removes the main reason enterprise accounts evaluate a leaner competitor.
- **Primary success metric (initiative signal) , the leading indicator that tells you the gap is closing:** In-App Delivery Completion Rate
- **Guardrail metric (product signal) , the metric that must NOT drop; it protects your existing base:** Core Feature Daily Active Use (Dispatch Board, Route Optimizer, Compliance Checklist)
- **Decision window , how much time or data before you scale, pivot, or kill? minimum threshold to proceed?:** 4 weeks of data to analyse
- **Draft your full hypothesis sentence , one to three sentences; quote the metric, name the persona, name the outcome:** Providing a single-tap delivery completion will lead drivers like Diego to record deliveries in the app instead of texting. We'll know it works when the **In-App Delivery Completion Rate** rises above its baseline while core feature use holds, giving a complete system of compliance records
