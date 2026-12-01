# AI Coding Agents Need Guardrails and Specs, Not Vibes

## Draft: Section 1, Verification: An Environment We Can Trust (slides 8–15, 20:00)

**Goal of the section:** show that "trust the agent" isn't a feeling. It's a property of the environment around it. Every layer cuts some of the bad branches from the tree on slide 7.

**The one sentence to remember:** *A rule that doesn't fail the build is only a wish.*

**Flow:** Why prose rules fail → what the agent may not do → code quality → security → tests → testing the tests → trusting the checks → the human, and the honest limits

**Tool used in examples and demos:** Codex (or now named only ChatGPT).

**Where the examples come from:** my experience from the past few years of building with agents, across different projects. Present them that way: "this is what I do", "this is what I learned", never as one specific project.

| # | Slide title (as shown on the slide) | Time | Ends at |
|---|---|---|---|
| 8 | Are We Building It Right? | 1:30 | 7:30 |
| 9 | Boundaries: What the Agent May Not Do | 3:00 | 10:30 |
| 10 | Code-Quality Gates | 3:00 | 13:30 |
| 11 | Security Gates | 2:30 | 16:00 |
| 12 | Tests the Agent Can't Fake | 2:30 | 18:30 |
| 13 | Testing the Tests | 4:00 | 22:30 |
| 14 | Can We Trust the Checks? | 1:30 | 24:00 |
| 15 | Green Doesn't Mean Correct | 2:00 | 26:00 |

"Ends at" continues from the opening, which ends at 6:00.

---

## Slide 8: Are We Building It Right? (1:30)

**Title on the slide:** Are We Building It Right?
**Subtitle:** Verification: an environment we can trust

**On the slide**

> **Are We Building It Right?**
> *Verification: an environment we can trust*
>
> > A rule that doesn't fail the build is only a wish.
>
> [Layers diagram: six stacked bands, from outside to inside]
> **Boundaries → Code quality → Security → Tests → Tests of the tests → Human review**

**Say**

> "Let's start with the first question: are we building it right?"
>
> "The first thing I learned over these years: an agent doesn't ignore rules on purpose. But when a rule written in an AGENTS.md file is in the way of a passing result, the agent takes the shortest path to green. And sometimes the shortest path is to change the test, add an `eslint-disable`, or skip the check."
>
> "So my rule is simple: **a rule that doesn't fail the build is only a wish.** If something matters, a tool must check it, and the agent must not be able to switch that tool off."
>
> "These are the layers I use. We'll go through them from the outside in: first what the agent may not do at all, and at the end, the human. Each layer cuts some of the bad branches from the tree you just saw."

**Show / do**

- Point back to slide 7's tree with a gesture on "bad branches".
- Show the layers diagram all at once; it's the map of this section. Come back to it with a small highlight on each following slide (optional: the current layer in color, the others grey).

---

## Slide 9: Boundaries: What the Agent May Not Do (3:00)

**Title on the slide:** Boundaries: What the Agent May Not Do

**On the slide**

> **Boundaries: What the Agent May Not Do**
>
> **Allow** · **Ask** · **Forbid**
>
> [Screenshot: a Codex rules file]
> ```python
> prefix_rule(pattern = ["npm", "test"],   decision = "allow")
> prefix_rule(pattern = ["git", "push"],   decision = "prompt")
> prefix_rule(pattern = ["git", "commit"], decision = "forbidden")
> prefix_rule(pattern = ["git", "reset"],  decision = "forbidden")
> ```
>
> - **Protect the ruler:** linter configs, thresholds, CI and hooks are off-limits; a check fails if they change
> - **Secrets stay out of reach:** not in the repository, not in the agent's workspace
> - **One path to a commit:** a script that checks everything first

**Say**

> "The first layer is the simplest: what the agent may not do at all. In Codex these are the rules: every command is allowed, needs my approval, or is forbidden. Other tools have the same three levels under different names."
>
> *(Point at the rules.)* "Running the tests: allowed, always. Pushing: Codex asks me first. Committing and resetting: forbidden."
>
> *(Callback.)* "Remember Day 5 from the beginning? `git reset --hard`? With these rules the agent can't even run that command. And it doesn't need to: every task is committed only after all its checks pass, so the worst case is going back one task, not back to square one."
>
> "Second idea: **protect the ruler.** If the agent can edit the ESLint config, it can make any lint error disappear. So everything that defines 'good enough' is protected: the linter and formatter configs, coverage thresholds, CI, the hooks, even the instruction files. And it's not a request in a prompt: a check compares those files with the last commit and fails if they changed. The agent can propose a change. It can't make one."
>
> "Secrets: the agent never sees them. They're not in the repository and not in the workspace the agent works in."
>
> "Third: **one path to a commit.** The agent doesn't run `git commit`. A script does, and that script first checks that the review passed, that the right files changed, and that nothing protected was touched. If anything is wrong, it refuses."

**Show / do**

- Read the four rules from top to bottom: allow, ask, forbid, forbid.
- On "protect the ruler", use your hand as a ruler and pretend to bend it. A small visual joke helps the term stick.

---

## Slide 10: Code-Quality Gates (3:00)

**Title on the slide:** Code-Quality Gates

**On the slide**

> **Code-Quality Gates**
>
> [Pipeline diagram, left to right]
> **Format → Lint → Analyzers → Build (warnings = errors) → Limits**
>
> Three examples:
> - **Banned APIs:** `DateTime.Now`, `Random`, `.Result`, `TODO` comments
> - **Limits are errors:** method ≤ 40 lines, nesting ≤ 3, cognitive complexity ≤ 15
> - **Every suppression is counted:** `eslint-disable`, `@ts-ignore`, `#pragma` → over the baseline = fail
>
> [Small loop diagram]
> **Codex writes → hook runs → check fails → the error message is Codex's next instruction**

**Say**

> "The second layer: code quality. This is nothing new. Formatters, linters and analyzers have existed for decades. The difference is how strict I am: **everything is an error, nothing is a warning.** Agents ignore warnings, and so do we."
>
> "Three examples I like."
>
> "**Banned APIs.** The agent can't use `DateTime.Now` or `Random` directly. It must use an injected clock and random source, so the code is testable. It can't leave a `TODO` either: a follow-up goes into a file, not a comment nobody reads."
>
> "**Limits are errors.** Methods up to 40 lines, nesting up to three levels. Agents love long methods. These limits force small pieces that the next session, or the next person, can still understand."
>
> "**Every suppression is counted.** This is the important one. The fastest way to fix a lint error is `eslint-disable`. So every kind of suppression is counted, and if the count goes above the committed baseline, the build fails."
>
> *(Loop diagram.)* "And how does Codex find out? Through **hooks**. A hook runs the check automatically when Codex changes something, or before a commit. The interesting part: the failure message becomes Codex's next instruction. I don't have to say 'fix the lint error'. The check says it, and Codex fixes it on its own."

**Show / do**

- Point along the pipeline left to right in one quick movement. Don't explain each tool.
- On "every suppression is counted", pause. This one is new for most people.
- Optional: a 10-second screenshot of a real hook failure in Codex.

---

## Slide 11: Security Gates (2:30)

**Title on the slide:** Security Gates

**On the slide**

> **Security Gates**
>
> | Risk | Gate |
> |---|---|
> | A secret in the code | **gitleaks** on every commit, and on the full history in CI |
> | Insecure patterns | **Semgrep** with our own rules (raw SQL, unsafe comparisons) |
> | Vulnerable packages | **Dependency scans** fail on high/critical issues that have a fix |
> | A hijacked dependency | **Pinned versions**: actions by commit SHA, images by digest |
> | "The agent added a package" | **A human approves every new dependency** |

**Say**

> "Third layer: security. Agents write insecure code for the same reason people do: the insecure version is usually shorter."
>
> "Secrets: gitleaks runs on every commit, so a key never gets into the history."
>
> "Patterns: Semgrep, with a few rules of our own. For example, raw SQL built from a string, or comparing a token with a normal `==`."
>
> "Dependencies: scans fail the build on high and critical vulnerabilities that already have a fix. And everything is pinned: GitHub Actions by commit hash, container images by digest. A tag can be moved to other code. A hash can't."
>
> *(Last row, slower.)* "And the most important one: **a new dependency always needs a human.** Agents add packages easily. Sometimes they add a package that doesn't even exist, and an attacker has registered that name. That's called slopsquatting. So the lock files are protected, like the ruler: a changed lock file means I review it before anything is committed."

**Show / do**

- Go through the table row by row (one click per row if you can).
- "Slopsquatting" will get a reaction. Let it.

---

## Slide 12: Tests the Agent Can't Fake (2:30)

**Title on the slide:** Tests the Agent Can't Fake

**On the slide**

> **Tests the Agent Can't Fake**
>
> - **Scenarios before code:** written and approved first; the agent can't change them
> - **Real database:** Testcontainers, no mocked database
> - **Test lint:** no `if` or loops in tests, no `.skip` / `.only`, no test without an assertion
> - **Errors fail tests:** a logged error or console warning fails the test, even if every assertion passes
> - **Random order:** a test that depends on another one fails
>
> [Small code block]
> ```gherkin
> Scenario: A customer can't place the same order twice
>   Given a customer who placed an order
>   When the customer submits the same order again
>   Then no second order is created
> ```

**Say**

> "Fourth layer: tests. Everyone has tests. The question is whether the agent can fake them."
>
> "And it can, in many ways. It can write a test without an assertion. It can mock the database, so the test passes but proves nothing about real behavior. It can compute the expected value with the same code it's testing, so the test always agrees with the code. Or it can simply change the test until it passes."
>
> *(Point at the scenario.)* "So: the expected behavior is written **before** the code, in business language, like this scenario. It's reviewed, and from then on the agent can't change it. The agent writes the code that makes it pass, not the other way around."
>
> "Database tests run against a real database in a container. The test code itself is linted: no conditions, no loops, no skipped tests, no test without an assertion. If the code logs an error during a test, the test fails, even when the assertions pass. And the tests run in random order, so hidden dependencies between them show up."

**Show / do**

- Read the Gherkin scenario aloud in a normal voice. It reads like a sentence, which is the point: a person can review it without reading code.

---

## Slide 13: Testing the Tests (4:00, including a 60-second clip)

**Title on the slide:** Testing the Tests
**Subtitle:** Mutation testing

**On the slide** (in steps)

> **Step 1: code and a test (100% coverage)**
> ```ts
> function discount(total: number) {
>   if (total >= 100) return total * 0.9
>   return total
> }
>
> test('gives 10% off big orders', () => {
>   expect(discount(150)).toBe(135)
> })
> ```
>
> **Step 2: the mutant**
> ```ts
>   if (total > 100) return total * 0.9   // >= changed to >
> ```
> Test still passes → **mutant survived** → the test is too weak
>
> **Step 3: the fix**
> ```ts
> test('gives 10% off from exactly 100', () => {
>   expect(discount(100)).toBe(90)
> })
> ```
> → **mutant killed**
>
> **Bottom:** Coverage shows what ran. Mutation testing shows what your tests would notice.

**Say**

> "And now my favorite layer. If the agent writes the code **and** the tests, who checks the tests?"
>
> *(Step 1.)* "Here's a function and a test. Coverage: one hundred percent. Every line ran. Looks perfect."
>
> *(Step 2.)* "Mutation testing changes your code on purpose. Here it changes 'greater or equal' to 'greater'. That's a real bug: an order of exactly 100 no longer gets the discount. And our test… still passes. The mutant survived. One hundred percent coverage, and the test didn't notice a real bug."
>
> *(Step 3.)* "The fix is one more test, at the boundary. Now the mutant dies."
>
> "Tools like Stryker do this automatically: hundreds of small changes, and for each one, some test must fail. The rule I use is strict: **in the code a change touched, every mutant must be killed.** Plus 90% coverage of changed lines, and a limit that combines complexity and coverage, so complex code must be well tested."
>
> "Let me show you what this looks like with Codex."
>
> *(Play the clip.)*
>
> *(After the clip.)* "Codex wrote code and tests. Everything was green. Mutation testing found a test that wasn't really testing. The report told Codex exactly which mutant survived, and it added the missing assertion. I didn't say a word."

**Show / do**

- Reveal the three steps one by one. Don't show the mutant before the audience has seen the "perfect" test.
- On "and our test… still passes", pause for two seconds.

---

## Slide 14: Can We Trust the Checks? (1:30)

**Title on the slide:** Can We Trust the Checks?

**On the slide**

> **Can We Trust the Checks?**
>
> **1. Every check must be seen to fail once**
> Break the rule on purpose → the check must go red → undo
>
> **2. Cheap checks always, heavy checks at integration**
>
> | When | What runs | Time |
> |---|---|---|
> | While the agent codes | Format, lint, its own tests, on changed files | Seconds |
> | Review of a task | The whole repository, except the slowest checks | Minutes |
> | Before the merge | Everything: integration, mutation, browser tests | Long, once |
> | CI | The same again, on a clean machine | |

**Say**

> "Two last questions about the checks themselves."
>
> "First: how do you know a check works? A misconfigured mutation tool can report every mutant killed while testing nothing. So every new check must be **seen to fail** once: break the rule on purpose, watch it go red, then undo it. A check that never failed may be checking nothing."
>
> "Second: doesn't all this take forever? Mutation testing on every change would. So the checks run in layers: the cheap ones constantly, in seconds, on the files the agent changed. The whole repository once per task, in the review. And the slow ones, like mutation testing, once before the merge. Every check runs, but each one only at the step where it's worth it."

**Show / do**

- On "seen to fail", make a "break it" gesture, then point at the red.
- Read the table from top to bottom quickly. The point is the shape (seconds → minutes → once), not the details.

---

## Slide 15: Green Doesn't Mean Correct (2:00)

**Title on the slide:** Green Doesn't Mean Correct

**On the slide**

> **Green Doesn't Mean Correct**
>
> - **The author doesn't approve its own work:** a fresh Codex thread reviews the change, without the author's context
> - **A bug starts with a failing test:** someone else must see it fail before the fix
> - **I still read the code**
>
> **Honest limits**
> - If the spec is misread, the tests share the misreading, and everything stays green
> - It costs time to set up: build it before the first feature

**Say**

> "The last layer is the human, and a second opinion."
>
> "The thread that wrote a change never approves it. A fresh Codex thread reviews it, without the author's conversation, so it can't be convinced by the author's explanation. And when there's a bug, the fix starts with a test that fails because of the bug, and someone else confirms that it fails for the right reason."
>
> "And then there's me. **I still read the code.** With all these guards I rarely find a problem anymore. But I've been reading code every day for twenty years, and it's still how I understand what was actually built. More clearly than any spec."
>
> "Now, honestly: is all this enough? No. All these checks answer one question: is it built **right**? If the agent misunderstood what I wanted, the tests misunderstand it too. Everything stays green, and it's still the wrong thing."
>
> "That's the second question from the beginning: are we building the **right** thing? And that's where specs come in."

**Show / do**

- Slow down on "I still read the code". It's personal, and it's what the audience will remember.
- On the bridge sentence, gesture back to the tree: the cuts near the root.
- Move to the next section.

---

## What to prepare for this section

- [ ] **Layers diagram** (slide 8): six bands; ideally reused on slides 9–15 with the current layer highlighted.
- [ ] **Codex rules file** (slide 9): a real screenshot from the demo repository. Check the rule syntax and the three decision names (allow / prompt / forbidden) against the current Codex documentation.
- [ ] **One real hook failure in Codex** (slide 10, optional): a screenshot of a lint or suppression failure.
- [ ] **The Gherkin scenario** (slide 12): the one in this draft, or one from the demo repository.
- [ ] **The mutation clip** (slide 13): 60 seconds, recorded in Codex in a small demo repository (e.g. the discount function), sped up where Codex thinks. Add captions so it works without sound.
- [ ] **Timing:** this section has the most content. If it runs long, shorten slide 11 (read only the first and last row) and slide 14 (skip the table, keep the two sentences).
