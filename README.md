# Pick Your Panel

![Comic in four steps. 1: a person asks, Should I build this app? 2: they approve five suggested roles. 3: an app market analyst, a customer, an iOS developer, a privacy and consumer law specialist and a sceptical bootstrapped investor answer in separate booths. 4: a blindfolded judge compares answers A to E and gives a verdict.](images/how-it-works.png)

*Illustrated example, not a recorded result. In the real skill you approve or change the roles by replying in the chat.*

A Claude skill that chooses five advisors for your question, lets you change them, and has a blind judge weigh their answers.

A pricing decision and a conflict in your team need different people in the room. So this skill has no fixed cast: the roles depend on what you ask.

## How it works

1. **You ask.** Type `/pick-your-panel` and your question.
2. **Claude suggests five roles.** At least one must argue against the idea, and at least one must represent the people affected.
3. **You approve or change them.** No agents start before you say yes.
4. **Five advisors answer separately.** They don't see each other's answers.
5. **A blind judge compares them.** It sees answers A to E, not the role names.
6. **You get a verdict:** a recommendation, a first step, where the advisors disagreed, what they all missed, and who gains and who pays.

## Example panel

> `/pick-your-panel Should our clinic charge a fee for missed appointments?`

This is an illustration of the kind of panel you might see, not a recorded result:

- **Clinic operations lead:** lost time, waiting lists, admin work
- **Patient on a low income:** fairness and access to care
- **Receptionist:** who has to explain and collect the fee
- **Healthcare lawyer:** whether the fee is allowed, and how to announce it
- **Behaviour researcher:** whether fees really reduce missed appointments

## Install

**Claude Code**

Copy `SKILL.md` to `~/.claude/skills/pick-your-panel/SKILL.md`, then start a new session.

**Claude app**

Put `SKILL.md` in a folder called `pick-your-panel`, zip the folder, and upload it where you manage skills in Claude's settings. If your account belongs to an organisation, its settings decide whether you can add skills.

## Use

| Type | What happens |
|---|---|
| `/pick-your-panel [question]` | Shows the five roles and waits for your OK |
| `/pick-your-panel go [question]` | Starts immediately with the roles Claude chose |

The skill tells Claude to run only on this command. That is an instruction, not a technical lock. In Claude Code you can add a real lock with one extra line in the top section of `SKILL.md`:

```yaml
disable-model-invocation: true
```

## Design choices

- **Only on command.** Being unsure in a chat should not start an expensive process.
- **Approval before spending.** Choosing the wrong roles is cheap to fix before the agents run, and wasteful after.
- **One blind judge.** Hiding the role names helps the judge look at the reasoning, not at the job title.
- **Who gains, who pays.** A good decision for one side is often paid for by another. The verdict has to say so.
- **No folder scanning.** The skill uses the conversation and the files you point to.

## Limits

- **The advisors are one AI model in five roles.** They share the same knowledge gaps, so agreement between them is not proof.
- **The roles are simulations.** A simulated lawyer is not a lawyer. Check legal, medical and financial points with a professional.
- **It costs more than a normal answer.** A full run uses six agents, and some may search the web.
- **It has not been benchmarked.** Use it to find objections and options you missed, not to outsource the decision.

## Credits

The idea of several advisors and a final verdict comes from Andrej Karpathy's [LLM Council](https://github.com/karpathy/llm-council), which uses different AI models, and from the [LLM Council skill](https://github.com/aiwithremy/claude-skills-llm-council) by [Ole Lehmann](https://x.com/itsolelehmann), which uses five fixed thinking styles inside Claude.

Made by Ozren Čolić, with Claude.

## Licence

[MIT](LICENSE)
