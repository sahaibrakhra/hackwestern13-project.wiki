# Functional Requirements — FinPet

This document outlines the core functional requirements for **FinPet**, detailing how the mascot interface, financial tracking engine, and interactive literacy modules work together to support Gen Z users.

---

## Priority Legend
* **Must Have:** Core features required for the minimum viable product (MVP) and live hackathon demo.
* **Should Have:** High-value features that deepen user engagement and habit formation if time permits.
* **Could Have:** Stretch goals and polish features for future iterations.

---

## Core Requirements Matrix

| ID | Feature / Module | Requirement Description | Priority | Acceptance Criteria |
| :--- | :--- | :--- | :--- | :--- |
| **FR-01** | **Mascot Onboarding & Customization** | Users must be able to select, name, and customize an initial virtual mascot during onboarding. | Must Have | User selects a mascot archetype, assigns a custom name, and the customized mascot renders immediately on the main dashboard. |
| **FR-02** | **Financial Baseline & Goal Setup** | Users must be able to input their monthly income, fixed expenses, and a target savings/emergency fund goal. | Must Have | System stores user financial parameters and calculates a recommended weekly discretionary budget and emergency fund target. |
| **FR-03** | **Expense & Savings Logging** | Users must be able to log daily expenses (categorized as Needs, Wants, or Savings/Investments) or connect mock/live transaction feeds. | Must Have | Submitting a transaction updates the user's current budget balance and triggers an immediate mascot state evaluation. |
| **FR-04** | **Mascot State & Health Engine** | The mascot's visual mood, energy level, and "shield" (emergency buffer) must dynamically reflect the user's financial adherence. | Must Have | Staying within budget increases mascot happiness/XP; hitting savings milestones strengthens the emergency shield; overspending triggers a concerned/low-energy state without punitive shaming. |
| **FR-05** | **Conversational Mascot Interface** | The mascot must serve as the primary UI communication layer, delivering contextual nudges, spending insights, and check-ins. | Must Have | Dashboard displays a speech bubble/chat panel where the mascot translates raw budget metrics into plain-language feedback tailored to recent user actions. |
| **FR-06** | **Interactive Micro-Lessons** | The mascot must offer short, scenario-based financial literacy modules (e.g., emergency funds, TFSA basics, compound interest, credit utilization). | Should Have | Completing a 1–2 minute interactive lesson awards mascot care items/XP and updates the user's literacy progress tracker. |
| **FR-07** | **Habit Streaks & Care Rewards** | Users must earn in-app care currency (e.g., treats, accessories, habitat upgrades) by maintaining daily check-in streaks and weekly budget targets. | Should Have | Consecutive days of logging or staying under budget increment a streak counter and unlock cosmetic or care items in the mascot inventory. |
| **FR-08** | **Spending & Wellness Analytics** | Users must be able to view a visual breakdown of their spending habits alongside their self-reported financial stress level over time. | Could Have | Analytics view renders a clean chart comparing weekly savings growth against pre/post-check-in financial confidence scores. |

---

## Core System Loop

1. **Input:** The user logs a transaction or updates a savings goal (`FR-02`, `FR-03`).
2. **Evaluation:** The backend recalculates budget adherence and emergency buffer progress (`FR-04`).
3. **Feedback:** The mascot updates its visual state and delivers a plain-language nudge or celebration (`FR-05`).
4. **Growth:** Consistent habits unlock micro-lessons and care rewards, reinforcing long-term financial confidence (`FR-06`, `FR-07`).