# Non-Functional Requirements — FinPet

This document defines the quality attributes, aesthetic direction, privacy standards, and system constraints for **FinPet**, modeled after the warm, low-stress, habit-forming design philosophy of **Finch** and tailored to **Canada Life's** emphasis on trust and holistic well-being.

---

## Priority Legend
* **Must Have:** Non-negotiable baseline standards for security, usability, and visual tone in the MVP.
* **Should Have:** Quality benchmarks that elevate responsiveness and accessibility during judging and user testing.
* **Could Have:** Production-grade scalability and polish targets for post-hackathon expansion.

---

## Quality Attributes Matrix

| ID | Category | Requirement Description | Target Metric / Standard | Priority |
| :--- | :--- | :--- | :--- | :--- |
| **NFR-01** | **Aesthetic & Emotional Tone (Finch-Inspired)** | The UI must adopt a warm, gentle, pastel-accented aesthetic with soft rounded cards, expressive mascot animations, and non-judgmental copywriting to minimize financial anxiety. | 0 punitive/red-alert states for missed targets; positive framing across 100% of mascot dialogue prompts. | Must Have |
| **NFR-02** | **Privacy & Financial Data Protection** | All personal financial inputs (income, expenses, savings balances) must be encrypted in transit and at rest, with zero unauthorized third-party data sharing. | HTTPS/TLS 1.3 for all API calls; encrypted database storage; no real banking credentials stored in plain text or client logs. | Must Have |
| **NFR-03** | **Low-Friction Onboarding & Interaction** | Users must be able to hatch/customize their mascot, set a baseline goal, and log their first habit within a single guided session without financial jargon. | Onboarding flow completed in ≤ 90 seconds; daily expense/habit check-in completed in ≤ 3 taps/clicks. | Must Have |
| **NFR-04** | **Real-Time Mascot Responsiveness** | Mascot state transitions (mood shifts, speech bubbles, shield updates) must feel immediate after a user logs an expense or completes a micro-lesson. | UI feedback and mascot state rendering within < 300 ms of user action. | Must Have |
| **NFR-05** | **Cross-Device Responsiveness** | The interface must adapt cleanly across mobile viewports (primary Gen Z habit-tracking form factor) and desktop browsers (for live hackathon judging). | Responsive layout supporting screen widths from 360px (mobile) to 1440px+ (desktop) with no horizontal overflow. | Should Have |
| **NFR-06** | **Accessibility & Readability** | Soft pastel themes must still maintain high text legibility and clear visual hierarchy for all users. | WCAG 2.1 AA contrast ratio (≥ 4.5:1) for all primary text, speech bubbles, and financial figures. | Should Have |
| **NFR-07** | **Reliability & Graceful Offline Handling** | Temporary network drops during expense logging or check-ins must not lose user progress or break mascot state synchronization. | Local state caching with automatic sync retry; zero unhandled crashes during demo sessions. | Could Have |

---

## Core Design Principles (Finch × Canada Life)

* **Calm Over Clutter:** Prioritize a clean, focused home screen centered on the mascot's habitat and 2–3 daily financial micro-actions rather than dense spreadsheets or multi-tab charts.
* **Compassion Over Guilt:** Following Finch's self-care model, overspending never "harms" or punishes the mascot—instead, the mascot gently prompts