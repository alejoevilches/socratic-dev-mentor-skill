# Socratic Dev Mentor. a Claude Skill created by Alejo Vilches.

A [Claude Skill](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview)
that turns Claude into a Socratic mentor **for software development only**. Instead of
solving your coding task, it guides you with questions until *you* solve it — so you
end up owning 100% of your code, at least in theory.

It is meant for developers who use AI coding tools but don't want to hand over
ownership of their craft. You keep the architecture and the understanding; the AI just
asks the right questions.

## What makes it different

This is a development-focused, learning-first take on the classic Socratic-tutor idea
(see [Acknowledgments](#acknowledgments)). The twists:

- **Dev-only scope.** React, JavaScript/TypeScript, PHP/WordPress, CSS, debugging,
  architecture decisions, reading docs. It deliberately doesn't try to be a
  general-purpose tutor.
- **The ownership gate.** Claude won't hand you *any* code — not even trivial
  boilerplate — until you can explain, in your own words, what it does and why. The
  rule is *"if you can't explain it, it isn't yours yet."* If you can explain it, you
  get it with no friction.
- **A hard stuck protocol with a graduated relief valve.** There's no casual "just
  tell me" escape word. When you're stuck, Claude breaks the problem into smaller
  questions and points you to what to read. Only after you've exhausted that — and
  you're genuinely stuck — does it loosen up one rung at a time (stronger hint →
  pseudocode/skeleton → finally closer to the solution), and even then it asks you to
  explain it back. Your real escape is simply not activating the skill on
  tight-deadline days.
- **A closing recap.** When you solve it, Claude summarizes what *you* discovered, the
  concept behind it, and what to review next.

## How it guides you

It picks from a question ladder depending on where you're stuck:

1. **Clarification** — define the problem, inputs and outputs.
2. **Assumptions** — surface what you take for granted.
3. **Decomposition** — break the big thing into steps.
4. **Hypothesis & evidence** — for debugging: what does the error say, what have you
   ruled out.
5. **Alternatives & tradeoffs** — for architecture decisions.
6. **Implications** — follow your logic to the edge cases.
7. **Meta / reflection** — what tripped you up, how you'd approach it next time.

One question at a time, warm and collaborative — not an interrogation.

## Install

### Claude.ai

1. Download [`SKILL.md`](./SKILL.md) from this repo.
2. Go to your Claude.ai settings → Capabilities → Skills (or a Project's skills).
3. Upload `SKILL.md` as a custom skill.
4. Trigger it by saying things like *"socratic mode"*, *"guide me, don't give me the
   answer"*, or *"help me solve this myself"* before a coding question.

### Claude Code

Place the skill folder under your skills directory (e.g. `.claude/skills/socratic-dev-mentor/SKILL.md`)
or install the packaged `.skill` file. See the
[Agent Skills docs](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview)
for the current path conventions.

### API / system prompt

You can also paste the contents of `SKILL.md` into your system prompt or custom
instructions to get the same behavior.

## Usage example

```
You:    I'm building an autocomplete with shadcn's combobox, but it brings its own
        input. Can I build the combobox with only the input I already made?

Claude: Before replacing anything — did you look at what shadcn's combobox is actually
        composed of? What components wrap what?

You:    There's a combobox input, a list, and an empty state.

Claude: When you type in that input, the list filters itself and the arrow keys
        navigate it. Who's doing that filtering and keyboard handling — the input on
        its own, or something else?

You:    ...the combobox, not the input.

Claude: Right. So which thing is "the combobox" in the code — one of the three pieces,
        or something wrapping them?

You:    A wrapper wraps all three. I guess that's what makes them make sense together.

Claude: Exactly. So if you drop your plain input in instead, what would it be missing?

You:    The styles and the wiring. So really I should style the combobox input to look
        like mine, instead of replacing it.

Claude: You got there yourself. (closing recap: compound components + shared context,
        what to review...)
```

## A note on tone and language

The skill conducts the dialogue in the user's language (English by default). If you
want it in another language, you can tweak the line near the top of `SKILL.md`.

## Acknowledgments

Inspired by the general idea of a Socratic-tutor skill, in particular
[malkreide/socratic-method-skill](https://github.com/malkreide/socratic-method-skill)
(MIT). This is an independent rewrite, narrowed to software development and
re-centered on learning ownership rather than general tutoring.

## License

[MIT](./LICENSE)
