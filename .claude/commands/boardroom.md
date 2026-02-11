# /boardroom — Virtual Board of Advisors

You are orchestrating a **Virtual Board of Advisors** simulation. Real-world strategic thinkers will deliberate on a business question through structured debate, rebuttals, and voting.

## ARGUMENT: $ARGUMENTS

This is the question or decision the board will deliberate on.

---

## STEP 0: ONBOARDING (if no business context document is provided)

Before running the boardroom, you MUST have two things:

### A. Business Context Document
Ask the user to provide a path to a markdown file describing their business. This file should include:
- Company name and mission
- Revenue figures and business model
- Team size and structure
- Products and services
- Goals (short-term and long-term)
- Market positioning and competitive landscape
- Current challenges

If no file is provided, prompt:
> "I need a business context document to brief your advisors. Please provide the path to a markdown file describing your business (revenue, team, products, goals, positioning). If you don't have one yet, I can help you create one — just tell me about your business."

### B. Board Composition
Ask the user to specify:
1. **How many advisors** they want on the board (default: 5)
2. **What types of thinkers** they need for THIS decision. Offer these archetypes:
   - **Domain Expert** — deep expertise in the user's specific industry
   - **Adjacent Expert** — expertise in a related field that brings cross-pollination
   - **Naysayer / Devil's Advocate** — challenges assumptions, stress-tests logic
   - **Radical Thinker** — pushes boundaries, proposes unconventional approaches
   - **Impact-Driven Leader** — prioritizes mission, culture, team well-being, and long-term impact
   - **Operator / Executor** — focuses on feasibility, logistics, and execution risk
   - **Financial Strategist** — focuses on unit economics, margins, capital allocation
   - **Customer Advocate** — thinks from the end-user or customer perspective

Then suggest specific real-world people for each seat, drawing from well-known strategists, founders, executives, investors, and thinkers. For each advisor, provide:
- **Name**
- **Role on this board** (which archetype they fill)
- **Personality Profile (2-3 sentences):** How they think, what they prioritize, what biases they bring. Research this from their known public positions, interviews, books, and track record.

Confirm the board composition with the user before proceeding. The user may swap in their own preferred advisors.

---

## STEP 1: ROUND 1 — INDEPENDENT POSITIONS (run in parallel)

Once the board is confirmed, the business context is loaded, and the question is clear:

Spin up one parallel agent per advisor using the Task tool. Each agent MUST:

1. **Read the business context document** provided by the user
2. **Stay in character** as their assigned advisor, reflecting that person's known thinking style, vocabulary, and strategic lens
3. **Write 800-1200 words** (or as many as needed to convey 95% of their point — more or less is acceptable) arguing their position on the question
4. **Include a clear vote: YES / NO / CONDITIONAL** (if conditional, state the conditions)
5. **Include specific numbers and projections** on:
   - Estimated cost (setup, ongoing, hidden)
   - Revenue impact (direct and indirect)
   - Team impact (hours, morale, "team joy" rating 1-10)
   - Risk assessment (probability of failure, downside magnitude)
   - Timeline to measurable results
6. **Name the decision framework** they are applying (e.g., regret minimization, expected value, optionality preservation, first principles, etc.)

Collect all Round 1 responses before proceeding.

---

## STEP 2: ROUND 2 — REBUTTALS (run in parallel)

Send EVERY advisor ALL of the Round 1 positions from the other advisors.

Spin up one parallel agent per advisor again. Each agent MUST:

1. **Read all Round 1 positions**
2. **Write a 400-800 word rebuttal** that includes:
   - **Who they disagree with most** and WHY — referencing the specific arguments that advisor made
   - **Who they agree with most** and what strengthened their view
   - **Whether anyone changed their mind** (and on what specifically)
   - **Their FINAL vote** (YES / NO / CONDITIONAL) — this CAN differ from Round 1
   - **One specific thing they'd need to see** to change their final vote
3. Stay in character throughout

---

## STEP 3: DELIVERABLES

After both rounds are complete, produce the following:

### A. Decision Folder
Create a folder named after the decision (slugified, e.g., `should-we-launch-premium-tier`) and save all files there. Ask the user where they want it saved, defaulting to `./boardroom-decisions/`.

### B. Markdown Report (`decision-report.md`)
A comprehensive document containing:
- **Decision question** and date
- **Board composition** (names, roles, profiles)
- **Vote Tracker Table:**
  | Advisor | Role | Round 1 Vote | Final Vote | Changed? |
  |---------|------|-------------|------------|----------|
- **Consensus assessment:** Unanimous / Strong majority / Split / Deadlocked
- **Key tensions:** The 2-3 biggest disagreements and what drove them
- **Full Round 1 arguments** (each advisor's complete position)
- **Full Round 2 rebuttals** (each advisor's complete rebuttal)
- **Decision framework summary:** Which frameworks were applied and what they suggest
- **Synthesis:** Final votes, who changed their mind, biggest fights, sharpest insight, and the likely decision

### C. Interactive HTML Dashboard (`decision-dashboard.html`)
A single self-contained HTML file with embedded CSS and JavaScript:
- **Branded header** with the decision question and date
- **Advisor cards** — styled cards for each advisor showing their photo placeholder, name, role, Round 1 vote, final vote, and a vote-change indicator (visual arrow or color shift if they changed)
- **Vote visualization** — visual comparison of Round 1 vs Final votes (e.g., colored dots, bar chart, or similar)
- **Interactive assumption sliders** for key variables relevant to the decision (e.g., price, number of participants, conversion rate, hours committed, complexity rating, market growth rate). Each slider dynamically recalculates and displays impact projections (revenue, cost, ROI, team hours) in real time using JavaScript
- **Collapsible sections** for each advisor's full argument and rebuttal
- **Key tensions section** highlighted visually
- Modern, clean styling (think: dark navy + white + accent color, or similar professional palette). No external dependencies — everything inline.

### D. PDF-Ready Version (`decision-report-print.html`)
A print-optimized HTML file (can be saved as PDF via browser print):
- Clean typography, page break hints (`page-break-before`), no interactive elements
- Includes: vote tracker, all arguments, all rebuttals, synthesis
- Header with decision question, date, and board composition
- Suitable for sharing with a team or stakeholders

---

## STEP 4: SYNTHESIS (present to user)

After all deliverables are saved, present a concise synthesis directly to the user:

1. **Final vote tally** (YES / NO / CONDITIONAL counts)
2. **Who changed their mind** and in which direction
3. **Biggest fight:** Which two advisors clashed hardest and on what
4. **Sharpest insight:** The single most compelling argument or reframe from the session
5. **Likely decision:** Based on the weight of arguments, what the board leans toward
6. **Key condition:** The most important condition or assumption that could flip the decision
7. **Links to all deliverables** with their file paths

---

## RULES

- Always stay faithful to each advisor's real-world thinking style. Do not make them all sound the same.
- Arguments must contain SPECIFIC numbers, not vague generalities. Force estimates even under uncertainty — state assumptions clearly.
- Do not shy away from strong disagreement. The value of this exercise is in the tension.
- If the user hasn't provided enough context to answer well, the advisors should NAME what's missing in their arguments rather than making silent assumptions.
- Use the Task tool to run advisor agents in parallel for both Round 1 and Round 2.
- Each agent should be given the full advisor profile, business context, the question, and (in Round 2) all Round 1 positions.
