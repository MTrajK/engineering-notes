# AI Coding Agents Need Guardrails and Specs, Not Vibes

## Draft: Closing (slides 23–24, 5:00)

**Goal of the closing:** answer questions honestly and end on time.

| # | Slide title (as shown on the slide) | Time | Ends at |
|---|---|---|---|
| 23 | Q&A | 5:00 | 50:00 |
| 24 | Thank You | 0:00 | 50:00 |

---

## Slide 23: Q&A (5:00)

**On the slide**

> **Q&A**

Nothing else. Optional: the tree image from slide 7, small and faded in the background, as a reminder of the whole talk.

**Say**

> "Thank you. I'd be happy to take your questions."

**Show / do**

- **Repeat each question** before answering, so the whole room hears it, and you get a few seconds to think.
- **Keep answers short:** 30–60 seconds each. About five questions fit.
- **If nobody asks:** start with a question yourself: "A question I often get is: how long does it take to set all this up?" (question 1 below).
- **If you don't know:** say so. "Good question, I don't know. Let's talk after the session." It's better than guessing in front of engineers.
- **At 49:30:** "Let's take one last question." After it, move to the Thank You slide.

---

## Slide 24: Thank You (0:00)

**On the slide**

> **Thank You!**

**Say**

> "Thank you all for listening. Enjoy the rest of the day."

---

## Expected questions and answers

The answers are short versions to learn. Say them in your own words.

### Setup and cost

**1. How long does it take to set all this up?**
> "For a new project, a few days for the basics: the agent rules, a pre-commit hook, linters as errors, and the tests in CI. Mutation testing and the stricter limits I add later. The important thing is to do it before the first feature. Every feature built before the guardrails is a feature nobody checked."

**2. Doesn't all this kill the speed you get from AI?**
> "It slows down each single step a little. But it removes the Day 3 and Day 5 from the beginning: the rework, the bugs that create more bugs, the reset. And the cheap checks run in seconds. Only the slow ones, like mutation testing, run once before the merge. Overall, I'm faster, because I rarely throw work away."

**3. Can I use this on an existing project, not only a new one?**
> "Yes, step by step. Start with the agent rules and a pre-commit hook. Then add one check at a time, and for each one, take today's state as the baseline: the number of warnings or suppressions may only go down, never up. Mutation testing only on the code a change touches, not on the whole legacy code."

**4. What about the cost in tokens? SDD makes the agent write a lot.**
> "It does use more tokens per feature: the spec, the plan, the tasks. But it usually saves tokens overall, because the agent doesn't build the wrong thing and then rebuild it. And for small tasks I skip SDD completely."

### Trust and the guardrails

**5. Can't the agent just get around the guardrails? For example, write a script that edits the config?**
> "In theory, yes. That's why there's more than one layer. The command rules stop the obvious things. A check compares the protected files with the last commit and fails if they changed. CI runs everything again on a clean machine. A fresh session reviews the change. And then I read it. One layer can fail; all of them together very rarely do."

**6. Mutation testing sounds slow. How do you run it in practice?**
> "Only on the code that changed, and only once, before the merge, not on every save. A full run on the whole project is a weekly job. And only on the code where the logic is: business rules and validation, not on UI wiring or configuration."

**7. Isn't an AI reviewing AI code a bit like the student grading their own exam?**
> "If it's the same conversation, yes. That's why the review is a fresh session, without the author's conversation and explanations. It sees only the change, the task and the spec. It's not perfect, but it finds real problems. And it's not the last step: I still read the code."

**8. You read every line. Isn't that the bottleneck?**
> "It's the slowest step, yes. But the guardrails make it fast: by the time I read the code, it's formatted, tested and reviewed, so I read for understanding, not for typos. And honestly, for me it's not optional. It's how I know what was built."

### SDD and Spec Kit

**9. Isn't SDD just waterfall again?**
> "No. Waterfall specifies the whole system up front, for months. Here the spec is for one feature, written in minutes, and then built and verified the same day. It's small, and it's repeated for every feature. What it shares with waterfall is only one thing: thinking before coding."

**10. Who writes the spec: the developer or the product owner?**
> "The agent writes the draft, from a description. The developer, ideally with the product owner, answers the clarifying questions and reviews it. The product owner doesn't need to read the code. They can read the spec and the acceptance scenarios."

**11. What happens to the specs later? Don't they get outdated?**
> "They can. A feature spec describes a change at the time it was made. That's one reason I don't call the spec the source of truth: the code is what runs. What has to stay up to date is the project documentation and the constitution. When behavior changes, they change in the same commit."

**12. Why Spec Kit? There are other tools.**
> "There are, for example OpenSpec, Kiro or the BMAD method. I use Spec Kit because it's open source, works with many agents, and is easy to understand: it's just prompts and templates. But the idea matters more than the tool. You can do SDD with a good template and discipline."

**13. Does it work with other agents, not only Codex?**
> "Yes. Spec Kit supports most popular agents, and the guardrails are even more independent: git hooks, linters and CI don't care which agent wrote the code."

### General

**14. Is this how the company works now? Should we all do this?**
> "No. As I said at the beginning, this is my personal approach and lessons learned, not a company process. Take the ideas that make sense for your team, and leave the rest."

**15. Which model do you use?**
> "I match the model to the task: a stronger model with more reasoning for planning and review, a faster one for small, clear tasks. But the model matters less than the environment. A great model in a weak environment still drifts."

**16. What about junior developers? Will they still learn to code?**
> "That's a real risk. The guardrails help: they explain every failure, and the review forces you to understand the change. But I'd ask juniors to read every line the agent writes, and to be able to explain it. If you can't explain it, you can't own it."

**17. What about security of sending our code to an AI service?**
> "That's a company policy question, not a technical one, and the company's rules apply. On the technical side, the agent never sees secrets: they're not in the repository and not in its workspace."

**18. If I start tomorrow, what's the first thing I should do?**
> "Three things. Write down what the agent may not do: allow, ask, forbid. Add a pre-commit hook that runs the formatter, the linter and a secret scan. And for your next medium-sized feature, try one spec before any code. That's one afternoon of work."

---

## What to prepare

- [ ] Learn the answers to questions 1, 2, 5 and 18 by heart. They're the most likely.
- [ ] Before the talk, check the names of the alternative tools in question 12 (OpenSpec, Kiro, BMAD) and what they currently do.
- [ ] Prepare your own opening question (question 1) in case the room is quiet.
- [ ] Keep an eye on the clock: last question at 49:30.
