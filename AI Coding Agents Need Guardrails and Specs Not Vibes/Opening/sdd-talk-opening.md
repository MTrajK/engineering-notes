# AI Coding Agents Need Guardrails and Specs, Not Vibes

## Draft: Opening (slides 1–7, 6:00)

**Goal of the opening:** get a laugh, find out where the room is, show the problem, and show the plan for the rest of the talk.

**Flow:** Title → Who Am I → Disclaimer → Joke → Pulse check → The problem → The plan

| # | Slide title (as shown on the slide) | Time | Ends at |
|---|---|---|---|
| 1 | AI Coding Agents Need Guardrails and Specs, Not Vibes | 0:15 | 0:15 |
| 2 | *(no title: the name is the headline)* | 0:30 | 0:45 |
| 3 | Before We Start | 1:00 | 1:45 |
| 4 | *(no title: the meme is the slide)* | 0:30 | 2:15 |
| 5 | Quick Pulse Check | 1:15 | 3:30 |
| 6 | The Vibe Coding Cliff | 1:00 | 4:30 |
| 7 | Pruning the Tree of Possibilities | 1:30 | 6:00 |

Slides 2 and 4 have no visible title on purpose: a title would only repeat what the image or the name already says. In your notes and in the slide sorter, call them "Who Am I" and "Make No Mistakes".

---

## Slide 1: AI Coding Agents Need Guardrails and Specs, Not Vibes (0:15)

**On the slide**

> Presentation's title: **AI Coding Agents Need Guardrails and Specs, Not Vibes**
> Presentation's subtitle: Verification with guardrails, validation with specs

No date, no agenda.

**Say**

> "Hello everyone. Thanks for coming. Today we'll talk about how to work with AI coding agents without relying on luck."

**Show / do**

- Don't read the title out loud. Let it stay up while you greet the room.
- Move to slide 2 right away.

---

## Slide 2: Who Am I (0:30)

**Title on the slide:** none. The name is the headline.

**On the slide**

> [Dragon Ball anime style image]
>
> **Meto Trajkovski**
> Team Lead Software Development
> Skopje

**Say**

> "I'm Meto, Team Lead Software Development here in Skopje."
>
> "I've been with the company for about two weeks, so I don't have an official photo yet. Until I do, this is me. Slightly more muscular, and with better hair."

**Show / do**

- Point at the image on the joke and pause for the laugh. Don't rush it.
- Don't read the slide. Name and role once, then the joke.

---

## Slide 3: Before We Start (1:00)

**Title on the slide:** Disclaimer

**On the slide** (one line under the title)

> The ideas in this talk are my own, not the company's way of working: lessons learned from working with LLM chats and coding agents since late 2022, shared to inspire, not as a process to adopt.

**Say**

> "Before we start, a short disclaimer. Everything you'll see today is my personal approach. It's not a company process and not a company goal."
>
> "It's what I've learned using LLM chats and coding agents since late 2022, when the first chats came out. Take it as an idea, as inspiration. Use what makes sense for you."
>
> "But if you remember only one thing today, remember this: **don't rely on AI agents blindly.** Our engineering experience is what makes them useful."

**Show / do**

- Slow down here. This is the only serious message of the opening.
- Stress "blindly" with a short pause before it.

---

## Slide 4: Make No Mistakes (0:30)

**Title on the slide:** none. The meme is the slide.

**On the slide**

> [The meme: muscular guy at the computer, "Build a $1B company. Make no mistakes."]

**Say**

> *(Let the room read it for 3–4 seconds. Say nothing.)*
>
> "So… why do we even need rules, specs and processes, when we can simply vibe like this?"
>
> *(Pause for the laugh.)*
>
> "OK, the meme is funny. But let's see what you actually do."

**Show / do**

- Click to the slide and stay silent until people react.
- Gesture to the muscle guy on "vibe like this".
- The last line leads into the questions. Raise your own hand while you say it.

---

## Slide 5: Quick Pulse Check (1:15)

**Title on the slide:** Quick Pulse Check

**On the slide**

> **Quick Pulse Check**
> *Keep your hand up while the answer is yes*
>
> 1. You use an AI coding agent / AI harness at least once a week
> 2. You've written rules for it: AGENTS.md, a rules file, skills
> 3. Something automatically blocks it: a hook, a CI gate, a denied command
> 4. You use a structured spec approach, like SDD or Spec Kit

Show the questions one by one (one click per question). Otherwise people read ahead and the chain doesn't work.

**Say**

> "Everyone, raise your hand and keep it up as long as the answer is yes."
>
> 1. "Who uses an AI coding agent, or an AI harness, at least once a week?"
> 2. "Keep your hands up if you've written rules for it: an AGENTS.md, a rules file, skills."
> 3. "Keep your hands up if something **automatically blocks** it: a hook, a CI gate, a denied command."
> 4. "And in the end, keep your hands up if you use a structured spec approach, like SDD or Spec Kit."
>
> "Thank you, hands down."

After each question, say one short line about what you see, for example:

- after 1: "Almost everyone." / "About half."
- after 2: "Good, many of you already guide the agent."
- after 3: "And this is where most hands go down. Rules on paper vs. rules that block: that's the first part of today."
- after 4: "And these are the people doing both. That's the second part of today."

**Show / do**

- Keep your own hand up during the chain. People follow your example.
- **Notice the numbers. They tell you where to spend your time:**
  - Few hands at question 3 → slow down in Part 1 (Verification).
  - Many hands at question 4 → shorten the SDD introduction and go to the demo faster.

---

## Slide 6: The Vibe Coding Cliff (1:00)

**Title on the slide:** The Vibe Coding Cliff

**On the slide**

> [Three panels]
>
> | **Day 1** | **Day 3** | **Day 5** |
> |---|---|---|
> | "This AI is amazing!" | "Why isn't this working?" | `git reset --hard` |
> | The app is 90% done before lunch | Every fix breaks something else | Nobody understands the code, not even the agent |

**Say**

> "We all know this story."
>
> *(Point at Day 1.)* "Day one: this is amazing. One prompt, and the app is ninety percent done before lunch."
>
> *(Day 3.)* "Day three: why isn't this working? Every fix breaks something else."
>
> *(Day 5.)* "Day five: `git reset --hard`. Nobody understands the code anymore, not even the agent."
>
> "A year ago this picture said hours, not days. Models are much better now. But **better models didn't remove the cliff. They moved it further away, and made it higher.** You fall later, with more code built on top."
>
> "Remember this `git reset --hard`. We'll come back to it."

**Show / do**

- Move or point left to right across the three panels as you tell the story.
- Say the cliff line slowly. It's the key sentence of the opening, and the title of the slide.

---

## Slide 7: Pruning the Tree of Possibilities (1:30)

**Title on the slide:** Pruning the Tree of Possibilities

**On the slide**

> **Left: "Build me a project management app."**
> [A full tree with endless branches]
>
> **Right: the same tree, pruned**
> - Near the root, cut by **Validation: Spec-Driven Development**, *before* the agent starts.
>   *Are we building the right thing?*
> - Further out, cut by **Verification: an environment we can trust**, *while* the agent works.
>   *Are we building it right?*
>
> **Bottom line:** Every path that's left is an acceptable one.

**Say**

> *(Left side.)* "Why does this happen? Because one sentence, like 'build me a project management app', opens a huge tree of possibilities. User roles, permissions, workflows, data model, edge cases. The agent has to guess every branch. And it guesses fast, so it goes deep into the wrong branch before anyone notices."
>
> *(Right side.)* "What we want is the same tree, pruned. Run the same spec through the agent twice and you get two different implementations: different names, different structure, both passing every gate. BUT THE OUTPUT WILL BE THE SAME ONE ACCEPTABLE."
>
> *(Near the root.)* "Some branches we cut **before** the agent starts: wrong roles, wrong scope, the wrong product. That's the spec. That's **validation**: are we building the right thing?"
>
> *(Further out.)* "Other branches we cut **while** the agent works. Code that breaks our standards, a security problem, a test that doesn't really test anything. That's our environment of checks. That's **verification**: are we building it right?"
>
> "I don't need the agent to find exactly my path. I need every path that's left to be acceptable."
>
> "That's the plan for today. We start with the environment, because without it even a perfect spec gets implemented badly. Then we add the spec on top."

**Show / do**

- First show only the left tree. Reveal the right side with a click, then the two labels one by one.
- Use your hands for the two cuts: one movement near the root (the spec), one further out (the gates).
- End by pointing at the "Verification" label. That's where the next section starts.

---

## Checklist before the talk

- [ ] Change the labels of the panel image from Hour 1 / 3 / 5 to Day 1 / 3 / 5.
- [ ] Set up the click-by-click reveals on slides 5 and 7.
- [ ] Rehearse the opening with a timer: it must end by 6:00. If the questions run long, shorten slide 6.
