# System Architecture — FinPet

This document outlines the technical structure, core use cases, domain classes, and runtime flow for **FinPet** (built for the **Canada Life** track).

---

## High-Level Architecture

FinPet follows a clean **Client ↔ Application/Mascot Engine ↔ Persistence & Dialogue Layer** structure so the mascot's visual state reacts immediately to financial inputs while keeping business rules decoupled from the UI:

* **Presentation Layer (UI & Mascot Stage):** Renders the personalized mascot, mood/energy animations, emergency "shield" gauge, speech bubble/chat panel, transaction quick-log modal, and micro-lesson cards.
* **Domain & Mascot State Engine:** Evaluates budget adherence, savings/emergency buffer progress, and streak milestones to compute mascot mood, XP, care items, and plain-language dialogue triggers.
* **Data & Dialogue Layer:** Stores user baselines, transactions, literacy progress, and mascot state (local/cloud DB), optionally paired with a prompt-constrained dialogue service/templates for supportive mascot responses.

---

## Core Use Cases

| Use Case ID | Actor | Use Case | Primary Flow & Outcome |
| :--- | :--- | :--- | :--- |
| **UC-01** | User | **Onboard & Hatch Mascot** | User picks mascot archetype & name, sets monthly income/fixed expenses/emergency goal → system creates profile, initializes mascot & shield baseline, and opens habitat dashboard. |
| **UC-02** | User | **Log Transaction / Savings Action** | User logs an expense (Need/Want) or savings/investment contribution → engine updates remaining budget & shield level, adjusts mascot mood/XP, and generates a mascot check-in message. |
| **UC-03** | User | **Complete Financial Micro-Lesson** | User opens a short scenario (e.g., emergency fund, TFSA, credit utilization) and answers a quick prompt → system awards XP/care items and reinforces the concept via mascot dialogue. |
| **UC-04** | User | **Review Weekly Wellness & Spending** | User opens progress view → system displays spending breakdown, emergency buffer progress, and streak/confidence trends. |

---

## Domain Class Diagram

```mermaid
classDiagram
    class UserProfile {
        +String id
        +String name
        +double monthlyIncome
        +double fixedExpenses
        +double emergencyGoal
        +double emergencySaved
        +int streakDays
        +logTransaction(Transaction tx)
        +getWeeklyDiscretionaryBudget() double
    }

    class Transaction {
        +String id
        +double amount
        +TransactionCategory category
        +String note
        +LocalDate date
    }

    class Mascot {
        +String id
        +String name
        +MascotArchetype archetype
        +MascotMood mood
        +int energy
        +int xp
        +double shieldStrength
        +List~CareItem~ inventory
        +evaluateFinancialState(UserProfile profile, Transaction latestTx)
        +generateDialogue(UserProfile profile) String
    }

    class MicroLesson {
        +String id
        +String topic
        +String scenarioPrompt
        +int xpReward
        +boolean completed
        +completeLesson(int chosenOption) boolean
    }

    class CareItem {
        +String id
        +String name
        +String category
        +boolean unlocked
    }

    UserProfile "1" --> "1" Mascot : cares for
    UserProfile "1" --> "*" Transaction : records
    UserProfile "1" --> "*" MicroLesson : completes
    Mascot "1" --> "*" CareItem : owns