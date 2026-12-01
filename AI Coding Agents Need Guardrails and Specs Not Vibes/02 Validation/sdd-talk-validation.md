# AI Coding Agents Need Guardrails and Specs, Not Vibes

## Draft: Section 2, Validation: Spec-Driven Development (slides 16–22, 19:00)

**Goal of the section:** show that Spec-Driven Development adds the one thing the guardrails can't check: whether we're building the right thing. Then show, in a live demo, how little Spec Kit really is, and what it produces.

**The one sentence to remember:** *SDD changes what comes first, not where the truth lives.*

**Flow:** Why we need validation → what SDD changes → where the rules live → install Spec Kit → run specify live → walk through a finished run → make it yours

**Tool used in the demos:** Codex (or now named only ChatGPT), with GitHub Spec Kit.

**Demo repository:** a small expense-tracker app, prepared in advance on two branches:
- `main`: the app with the guardrails from section 1, **without** Spec Kit (for the install demo).
- `demo/full-run`: the same app after a complete earlier run: constitution, spec, plan, tasks and the analyze report for one feature.

| # | Slide title (as shown on the slide) | Time | Ends at |
|---|---|---|---|
| 16 | Are We Building the Right Thing? | 2:00 | 28:00 |
| 17 | SDD Changes What Comes First | 1:30 | 29:30 |
| 18 | Who Reads What | 2:30 | 32:00 |
| 19 | Installing Spec Kit *(demo)* | 3:00 | 35:00 |
| 20 | Writing the Spec *(live demo)* | 4:00 | 39:00 |
| 21 | From Spec to Tasks *(demo)* | 4:00 | 43:00 |
| 22 | Make It Yours | 2:00 | 45:00 |

"Ends at" continues from the Verification section, which ends at 26:00. The closing (Q&A) follows at 45:00.

---

## Slide 16: Are We Building the Right Thing? (2:00)

**Title on the slide:** Are We Building the Right Thing?
**Subtitle:** Validation: Spec-Driven Development

**On the slide**

> **Are We Building the Right Thing?**
> *Validation: Spec-Driven Development*
>
> | | |
> |---|---|
> | **Verification** | Are we building the product right? |
> | **Validation** | Are we building the right product? |
>
> *Barry W. Boehm, "Verifying and Validating Software Requirements and Design Specifications", IEEE Software, 1984*
>
> | Use SDD when | Skip it when |
> |---|---|
> | The work is real, shared or long-lived | The task is tiny |
> | Mistakes are expensive to undo | The work is exploratory or throwaway |
> | Several people or sessions are involved | You can review the result in minutes |
> | You change an existing system | Being wrong is cheap |

**Say**

> "We just saw that all the checks answer one question: is it built right? Now the second question: are we building the right thing?"
>
> "These two questions aren't mine, and they aren't new. Barry Boehm wrote them down more than forty years ago. Verification: are we building the product right? Validation: are we building the right product? Everything in the previous section was verification. This section is validation."
>
> "Validation is about our input, not the agent's output. If my prompt is vague, the agent fills the gaps with guesses, and the guardrails check the guesses very carefully. Perfectly built, and still wrong."
>
> "Spec-Driven Development is one way to do validation with agents. And I want to be honest: it's not for everything." *(Point at the table.)* "For a small fix, or when I'm exploring an idea, a spec is overhead. I use it when the work is real, when mistakes are expensive, when more than one person or session works on it, and when I change an existing system."

**Show / do**

- Show the Boehm questions first, alone. Reveal the "when to use" table with a click.
- Point back to the tree: "the cuts near the root".

---

## Slide 17: SDD Changes What Comes First (1:30)

**Title on the slide:** SDD Changes What Comes First
**Subtitle:** not where the truth lives

**On the slide**

> **SDD Changes What Comes First**
> *not where the truth lives*
>
> | Vibe coding | Spec-driven |
> |---|---|
> | Prompt first | Intent first |
> | Code first | Spec first |
> | Requirements discovered later | Questions answered before code |
> | The agent makes hidden decisions | Decisions are written down |
>
> **Business:** `specify` → `clarify`  *(what and why, no tech stack)*
> **Technical:** `plan` → `tasks` → `analyze` → `implement`  *(how)*

**Say**

> "You'll often hear that with SDD 'the spec becomes the source of truth, not the code'. I don't believe that. The code is what runs in production. The code is what I read."
>
> "What SDD changes is **what comes first**. Instead of prompt first and code first, we start with intent, and we answer the questions before the agent writes code, not after. The decisions the agent would make silently are written down, where we can see them and correct them."
>
> *(Point at the two lines.)* "The process has two halves. The business half: what we're building and why, without any technology. And the technical half: how we build it. We'll see both in the demo."

**Show / do**

- Read the table row by row, left then right, as a contrast.
- Stress "not where the truth lives". It's your own position and it sounds confident.

---

## Slide 18: Who Reads What (2:30, including a short demo)

**Title on the slide:** Who Reads What

**On the slide**

> **Who Reads What**
>
> | `AGENTS.md` | `constitution.md` | `README.md` |
> |---|---|---|
> | **Read by the agent** (Codex) | **Read by Spec Kit** | **Read by humans** |
> | How to work in this repository: commands, boundaries, where the docs are | The project's principles: architecture, quality, testing, security | What the project is, how to start, how to contribute |
> | An index, not an encyclopedia | Each principle names the check that enforces it | The front door |
>
> **One owner per rule:** the files point to each other, they never copy each other

**Say**

> "Before we install anything, a quick word about three files, because people mix them up."
>
> "`AGENTS.md` is for the agent. Codex reads it at the start of every task. It says how to work in this repository: which commands to run, what not to touch, and where the documentation is."
>
> "The constitution is for Spec Kit. It holds the project's principles: architecture, quality, testing, security. Every spec, plan and task is checked against it."
>
> "And `README.md` is for humans. The front door."
>
> "Two lessons I learned the hard way. First: **one owner per rule.** If the same rule is written in all three files, sooner or later they say different things. So they point to each other instead of copying."
>
> "Second: **`AGENTS.md` is an index, not an encyclopedia.** Let me show you."
>
> *(Switch to the editor. Open `AGENTS.md`.)* "This is the whole file. Commands, boundaries, and links. The details live in the docs, and the agent reads only the document the task needs."
>
> *(Click one link, show the document it opens, go back.)*

**Show / do**

- Keep the demo under a minute: open `AGENTS.md`, scroll once, click one link, back to the slides.
- On "one owner per rule", hold up one finger.

---

## Slide 19: Installing Spec Kit (3:00, demo)

**Title on the slide:** Installing Spec Kit

**On the slide**

> **Installing Spec Kit**
>
> ```bash
> uvx --from git+https://github.com/github/spec-kit.git specify init --here --ai codex
> ```
>
> **What you get:**
> - `.specify/memory/constitution.md`: a template
> - `.specify/templates/`: spec, plan and tasks templates
> - `.specify/scripts/`: small helper scripts
> - the commands for Codex: one prompt file per step
>
> **What you don't get:** no runtime, no dependency, no service

**Say**

> "Now let's install Spec Kit. And I want you to see how little it is."
>
> *(Switch to the terminal, on the `main` branch.)*
>
> "One command. `uvx` downloads the installer, runs it once, and throws it away. Nothing is installed into the project's dependencies."
>
> *(Run the command. While it runs:)* "It asks which agent we use. We use Codex."
>
> *(When it's done, run `git status`.)* "And this is everything it added. A folder called `.specify` with a constitution template, the templates for the spec, the plan and the tasks, and a few helper scripts. And the commands for Codex: one prompt file per step."
>
> *(Open one command file.)* "And this is what a 'command' is: a text file. A prompt with instructions. You can read it, and you can change it. We'll come back to that at the end."
>
> "That's the whole installation. No runtime, no service, no dependency. Spec Kit is a well-designed set of prompts and templates."

**Show / do**

- Increase the terminal font size before the talk.
- If the network is slow, have a recording of the install ready, or switch to the `demo/full-run` branch and show the files there.
- Leave the terminal open for the next slide.

---

## Slide 20: Writing the Spec (4:00, live demo)

**Title on the slide:** Writing the Spec

**On the slide**

> **Writing the Spec**
>
> `/speckit.specify` *Users can select several expenses and delete them at once.*
>
> **A good spec answers six questions:**
> 1. What will be true when it's done?
> 2. What's in scope?
> 3. What's explicitly out of scope?
> 4. Which constraints must be respected?
> 5. Which decisions are already made?
> 6. How will we verify it?

**Say**

> "Now the interesting part. We'll write a spec for a small feature: deleting several expenses at once."
>
> *(Switch to Codex. Type the command and the one-sentence feature description. Send it.)*
>
> "Notice: one sentence. The same kind of sentence as 'build me a project management app'. The difference is what happens next."
>
> *(While Codex works, switch back to the slide.)* "While it works: what makes a good spec? It answers six questions." *(Go through them briefly.)* "What will be true when it's done? What's in scope, and what's explicitly **out** of scope? Which constraints? Which decisions are already made? And how will we verify it?"
>
> *(Back to Codex, when the spec is ready. Open `spec.md`.)* "Let's see what we got."
>
> - *(User stories.)* "Who wants what, and why."
> - *(Acceptance scenarios.)* "Given, when, then. Remember slide 12? These become the tests the agent can't fake."
> - *(Requirements and success criteria.)* "What must be true, in numbers where possible."
> - *(A `[NEEDS CLARIFICATION]` marker.)* "And this is my favorite part. The agent doesn't guess. It marks what it doesn't know. For example: should deleted expenses go to a trash, or be gone forever? A vibe-coding agent would have picked one silently."
>
> "The next step, `/speckit.clarify`, asks me exactly these questions, one by one, and writes my answers into the spec."
>
> *(Ask the audience.)* "Which of these questions would a vibe prompt have answered? None. The agent would have guessed all of them."

**Show / do**

- Have Codex open with the repository loaded **before** the talk. Only type the command live.
- The spec takes one to two minutes. Fill that time with the six questions; don't wait in silence.
- **If it fails or takes too long:** switch to the `demo/full-run` branch, open its `spec.md`, and continue with the same explanation. Don't apologize; say "here's one I made earlier".

---

## Slide 21: From Spec to Tasks (4:00, demo)

**Title on the slide:** From Spec to Tasks

**On the slide**

> **From Spec to Tasks**
>
> **constitution** → **spec** → **plan** → **tasks** → **analyze** → implement
>
> | File | Answers |
> |---|---|
> | `constitution.md` | Which rules always apply? |
> | `spec.md` | What, and why? |
> | `plan.md` | How: stack, architecture, data, constraints? |
> | `tasks.md` | In which small, testable steps? |
> | analyze report | Do they all agree with each other? |

**Say**

> "We don't have time to run every step live, so here's a run I made earlier, for the same kind of feature."
>
> *(Switch to the `demo/full-run` branch. Open the files one by one.)*
>
> *(Constitution.)* "The constitution: our principles. Look at this one: 'every rule is tested', and it names the check that enforces it: mutation testing. A principle without a check is only a wish, remember?"
>
> *(Spec.)* "The spec, after clarify: no open questions left."
>
> *(Plan.)* "The plan: now the technology. Which framework, how the data is stored, what the constraints are. Notice that this is the first time technology appears."
>
> *(Tasks.)* "The tasks: small steps, in order, and the tests come before the code they test. Each task is small enough to review on its own."
>
> *(Analyze report.)* "And this is the step I like most. Analyze reads the constitution, the spec, the plan and the tasks, and looks for contradictions **before** any code exists. Here it found one: the spec says deleted expenses can be restored for 30 days, and no task implements the restore."
>
> "Boehm described what to check in a specification: is it complete, consistent, feasible and testable? That's exactly what clarify and analyze automate."
>
> "And then `implement`. The agent works through the tasks, and every task runs into the guardrails from the first part: hooks, linters, tests, mutation testing. Spec and guardrails, together."

**Show / do**

- Prepare the files in editor tabs in this order, so you only click from tab to tab.
- Highlight in advance (or zoom in on) the three key spots: the constitution principle with its check, the first test task, the analyze finding.
- **Make sure the analyze report really contains a finding.** If your run found none, plant a small inconsistency in the spec before running analyze.

---

## Slide 22: Make It Yours (2:00)

**Title on the slide:** Make It Yours

**On the slide**

> **Make It Yours**
>
> - **The commands are prompt files:** read them, change them
> - **Wire in the guardrails:** `implement` ends every task by running the checks
> - **Every principle names its check:** no check, no principle
> - **Skip the ceremony for small things**
>
> > If the task matters, don't ask the agent for code first. Ask it to help you write the spec.

**Say**

> "Last slide of this part. Everything we saw is just prompt files and templates. So make it yours."
>
> "For example, I changed the `implement` command: every task ends by running the checks, and a task isn't done until they pass. That one change connects the spec to the guardrails."
>
> "Every principle in the constitution names the check that enforces it. If there's no check, it's not a principle; it's a wish."
>
> "And skip the ceremony when it doesn't pay off. A one-line fix doesn't need a constitution."
>
> *(Slower, final message.)* "So if you remember one thing from this part: **if the task matters, don't ask the agent for code first. Ask it to help you write the spec.** And then let the guardrails check every line it writes."
>
> "Thank you. Let's take your questions."

**Show / do**

- If you have a screenshot of your changed `implement` prompt, show it here for a few seconds.
- After the final sentence, pause for a second before "Thank you". Then move to the Q&A slide.

---

## What to prepare for this section

- [ ] **Demo repository** with two branches: `main` (guardrails, no Spec Kit) and `demo/full-run` (a complete earlier run).
- [ ] **Check the Spec Kit details** against the current version: the `specify init` flags for Codex, where it puts the Codex command files, and how the commands are called in Codex (for example `/speckit.specify` or `/prompts:speckit.specify`).
- [ ] **A short `AGENTS.md`** in the demo repository with commands, boundaries and links to docs (slide 18).
- [ ] **A constitution principle that names its check** (slide 21), e.g. "Every rule is tested: mutation testing must kill every mutant in changed code".
- [ ] **An analyze report with a real finding** (slide 21).
- [ ] **Your changed `implement` prompt** (slide 22), as a screenshot.
- [ ] **Check Boehm's four criteria** (complete, consistent, feasible, testable) against the 1984 paper before saying them on slide 21.
- [ ] **Fallbacks:** a recording of the install (slide 19) and the finished `spec.md` on `demo/full-run` (slide 20).
- [ ] **Timing:** the live demo on slide 20 is the biggest risk. If it runs over 4:00, cut slide 21 short: show only the constitution, the tasks and the analyze finding.
