---
name: pick-your-panel
description: "Five advisors chosen for the question, plus a blind judge. Use ONLY when the user's message starts with /pick-your-panel. Never use or suggest it for doubts, decisions, 'should I' questions or any other wording."
---

# Pick Your Panel

Five advisors, chosen for this specific question and approved by the user, answer independently. One judge, who doesn't know which role wrote which answer, weighs them and gives a verdict.

## Activation check (do this first)

Run only if the user's latest message starts with `/pick-your-panel`, or if it answers a question this skill asked in an active session (the clarifying question or the panel approval).

Otherwise stop and answer the message normally. Don't run a smaller version and don't suggest the skill. Sounding unsure, asking "should I", or using the word "panel" is not activation. Each command covers one question; follow-up questions about the verdict get normal answers without a new panel.

If the command comes with no question, use the topic just discussed if it is obvious, and name it in the panel message. If it isn't obvious, ask what the panel should look at.

## Step 1: Understand the question

Work out the real decision, what is at stake, and the constraints. Use this conversation and any files the user pointed to. Don't scan folders or open other files; if one would clearly help, ask for it in the panel message.

If a missing fact would change which roles are needed, ask one short question. Otherwise continue and state the assumption.

## Step 2: Choose the 5 roles

Choose roles for this question, not from a fixed list. A good panel follows these rules:

- Each role knows or cares about something the others don't. If two would give much the same answer, replace one.
- Roles are specific: "operations lead at a 50-person clinic", not "business expert".
- At least one role has a real reason to argue against the idea or against the user's current view.
- At least one role represents the people affected by the decision.
- Roles are types of people, not real named individuals.

Examples to show the idea, not to copy automatically:

| Situation | Possible roles |
|---|---|
| New business idea | Market and competition analyst; legal and regulatory specialist; engineering lead (feasibility, cost); target customer; sceptical investor |
| Difficult situation in a team | Peer; direct report; the manager's own boss; HR partner; communication coach |
| Changing a price | Loyal customer; new customer; finance lead; sales lead; competitor |
| Choosing a technology | Engineer who will maintain it; security specialist; finance lead; end user; someone who has migrated away from it |

### Decisions with several sides

Many decisions affect groups with different interests: buyers and sellers, patients and staff, teachers and parents, a company and its suppliers. For these:

1. Name the sides, usually two to four, including the organisation making the decision.
2. Give each main side its own role on the panel.
3. Make sure at least one advisor looks at second effects: how a gain for one side changes the behaviour of another.

## Step 3: Show the panel and wait

Before starting any agent, send a short message with:

1. The question in one or two sentences, including any assumption.
2. The 5 roles, each with one line on what it will look at.
3. A question: start with this panel, or change a role?

Then stop and wait. This is the user's chance to correct the panel before the expensive part. Skip the wait only if the user wrote `/pick-your-panel go`.

## Step 4: Run the 5 advisors

Start 5 sub-agents in parallel, one per role. The user's command is the explicit request to use sub-agents. If sub-agents aren't available, write the five answers one by one, each from its own role only, and tell the user they were not independent.

Give every advisor the same neutral question and facts. Don't reveal which answer you or the user prefer, unless the user's view is itself what is being tested.

Prompt for each advisor:

```
You are [role]. You care most about [what this role looks at].

Question: [neutral question]
Facts: [relevant context and constraints]

Answer only from your role. Other advisors cover other angles, so don't try to be balanced.
Cover: your view, your strongest reason, the biggest risk or opportunity others may miss, and what you would do.
Separate facts from opinions. Don't invent numbers, companies, laws or sources. If something is unknown, say so.
[Only for roles that depend on current facts: Use web search, at most 5 searches, and give source links.]
150-250 words, plain English, no introduction.
```

Roles on market, competition, law, prices or salaries depend on current facts, so they get the web search line if web search is available. A legal role must say which country it is talking about.

## Step 5: Run the blind judge

Start one new sub-agent as judge. Give it the question, the facts and the five answers labelled A to E in random order, without role names, so it judges the reasoning and not the title. Remove phrases that give the role away, such as "as a lawyer", without changing the argument.

Prompt for the judge:

```
You are the judge. Five advisors answered the question below from different angles.

Question: [neutral question]
Facts: [context]
Answers A to E: [answers]

Decide:
1. Which answer has the strongest reasoning, and why.
2. Which has the biggest weakness or an unsupported claim.
3. Where they truly disagree, and which side is better supported.
4. What all five missed.
5. Your recommendation, how confident you are (low, medium, high), and what would change your mind.
6. The one first step.
[Only for decisions with several sides: 7. The effect of your recommendation on each side ([names of the sides]): better, worse or unclear, and why. If one side pays for another side's gain, say so. Name one thing to measure for each.]

Judge the reasoning, not the number of votes. You may disagree with the majority.
Agreement is not proof: all five advisors are the same AI model.
Under 350 words, plain English.
```

## Step 6: Give the result

Replace the letters with the role names. Reply in chat in short, plain English, in the user's language, and create no files unless asked:

```
## Verdict: [topic]

**Recommendation:** [clear answer, with confidence level]

**First step:** [one action]

**Who gains, who pays:** [only for decisions with several sides: one line per side with the effect and what to measure]

**What each advisor said**
- **[Role]:** [one or two sentences]
(all 5)

**Where they disagreed:** [the real conflict and which side the judge preferred]

**What everyone missed:** [the gap]

**Check before you act:** [facts that are uncertain or need a real expert]
```

Keep source links for any researched facts. For legal, financial or medical questions, say that a real professional should confirm before the user acts. Offer the full advisor answers in one line at the end.
