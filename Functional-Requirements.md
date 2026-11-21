# FinPet Functional Requirements

**Hack Western · Canada Life Future Me Challenge**

FinPet helps Canadian Gen Z users build financial literacy and practise budgeting, saving, and investing habits through a customizable virtual mascot. The mascot guides short daily lessons, explains spending patterns, and celebrates progress. Users can complete lessons without sharing their income, expenses, or savings.

## Core Features

### FR-01 · Mascot Setup and Personality

- Let users pick, name, and customize a mascot during onboarding. Show it immediately on the dashboard.
- Let users upload their own picture and use AI to turn it into a short animated mascot video that loops on the dashboard. Show the still image while generation runs and keep it available if generation fails.
- Offer five personalities: **Vigilante**, **Evil** (playfully dramatic), **Just Tryna Be Normal**, **Hype Friend**, and **Quiet Coach**.
- Use the selected personality for dialogue, lesson prompts, and reactions. Keep the financial explanations accurate and supportive across all five personalities.

### FR-02 · Optional Budget and Savings Setup

- Let users skip setup and return to it whenever they want.
- Collect monthly take-home income, fixed expenses, and an optional savings or emergency fund goal.
- Calculate a suggested weekly discretionary budget using the money left after expenses and planned savings. Show the calculation and let users adjust the amount.
- Suggest an emergency fund target based on essential expenses when that information is available. Let users set their own target.

### FR-03 · Transaction Tracking and Regional Views

- Let users log transactions under **Needs**, **Wants**, or **Savings/Investments**.
- Support manual entry and a mock transaction feed for the demo. Add a live bank feed when an integration is available.
- Update budget and savings totals after each entry and immediately evaluate the mascot’s state. Track transfers to savings separately from expenses.
- Let users optionally tag spending by city or province and filter their spending breakdown by region.

### FR-04 · Mascot Reactions

- Award XP for meeting a weekly spending goal.
- Fill the mascot’s emergency shield as users log real contributions toward their emergency fund.
- When spending exceeds the plan, show a concerned or low-energy reaction and offer a supportive check-in with one concrete next step.
- When someone uses their emergency fund, reflect the lower balance in the shield and acknowledge what the fund helped them cover.

### FR-05 · Mascot Guidance

- Make the mascot’s speech bubble the main place for check-ins, spending insights, and savings updates.
- Explain changes in plain language using the user’s actual activity. For example, “You spent $28 more on takeout than you did by this point last month. Want to see what changed?”
- Link to a relevant lesson when the user wants to understand a decision or concept.

### FR-06 · Daily Financial Literacy Lessons

- Offer short, Duolingo-style lessons with one concept and one practical decision per session.
- Have the mascot introduce a realistic scenario, react to the user’s choice, and explain the result and trade-offs.
- Award XP or a care item for completing a lesson. Update the learning progress tracker and schedule a spaced review.
- Include an in-app **What do you want to learn?** feedback box for requests such as “How does credit card interest work?”
- Keep the complete learning experience available to users who skip budget setup.

## Streaks and Analytics

### FR-07 · Streaks and Care Rewards

- Track a daily streak when users complete a lesson, review a concept, or do a financial check-in.
- Award treats, accessories, or habitat upgrades for consistent practice and weekly budget goals.
- Store earned items in a mascot inventory and let users apply them to their companion.
- Make progress possible through learning and check-ins during weeks when users cannot afford to save.

### FR-08 · Spending and Financial Confidence Trends

- Show spending by category and highlight spikes compared with the same period in a previous month. For example, compare the first 14 days of this month with the first 14 days of last month.
- Show the dollar difference and let users view the transactions behind a spike.
- Let users filter spending by region when location tags are available.
- Let users optionally rate their confidence in managing their finances. Chart self-reported confidence and lesson mastery separately over time.

## Financial Literacy Curriculum

Research existing Canadian financial literacy courses and use them to decide what FinPet teaches and in what order. Start with the Financial Consumer Agency of Canada’s Financial Basics program, then consult other credible Canadian courses and official sources as needed. Link the sources used for each module.

Topics such as Canadian savings accounts, TFSAs, RRSPs, credit cards, loans, stocks, bonds, ETFs, mutual funds, portfolio allocation, compound growth, and early retirement are suggestions. Choose the final topics and sequence based on the research and what would help a beginner make everyday financial decisions.

For each lesson:

- Teach one concept in plain language through a short, original scenario grounded in a real-life decision.
- Have the mascot ask the user to make a choice. Show a concrete outcome and explain the trade-offs.
- Schedule spaced reviews that revisit the same concept with different numbers or a new situation. Bring missed concepts back sooner and increase the interval as users demonstrate understanding.
- Offer an optional practical next step, such as checking a credit card statement or setting a savings goal.
- Verify Canadian rules, eligibility, and limits against current official sources before including them.

Use the **What do you want to learn?** feedback box to collect ideas for future lessons.

[Research starting point — Financial Consumer Agency of Canada’s Financial Basics program](https://www.canada.ca/en/financial-consumer-agency/services/financial-basics.html)

## How Lessons Affect the Mascot

1. **Play.** The mascot presents a money decision. In a practice scenario, it might need to pay for a surprise laptop repair.
2. **See the result.** If the user pays a fictional $180 repair from a $250 emergency fund, the practice shield drops to $70 and the laptop gets fixed.
3. **Learn.** The mascot explains that the buffer covered the repair and shows how different weekly contributions would rebuild it.
4. **Earn.** Completing the scenario gives the user’s dashboard mascot XP or a care item.
5. **Review and apply.** FinPet brings back the concept in a new scenario and offers an optional real-world action. Practice balances stay inside the lesson. The dashboard shield reflects real savings the user logs.