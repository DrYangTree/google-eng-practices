---
name: google-eng-practices
description: "Google engineering practices for code review (from google/eng-practices): reviewer guidelines, CL/PR author guidelines, and emergency handling. Use when doing a code review, reviewing or authoring a PR/CL, writing PR/CL descriptions, splitting large changes into small ones, or handling/giving review feedback. 代码审查 / 代码评审 / PR 审查 / 写 PR 描述 / 拆分大改动 / 处理评审意见 时使用。"
---

# Google Engineering Practices — Code Review

Source: [google/eng-practices](https://github.com/google/eng-practices) (CC-By 3.0)

Trigger: code review, PR/CL review, reviewer guide, author guide, review feedback, review comments, small PRs, CL/PR descriptions, code review best practices. 代码审查、代码评审、PR 审查、评审反馈、写 PR 描述、拆小 CL。

## Terminology

- **CL** = changelist = one self-contained change (≈ PR / patch / MR)
- **LGTM** = "Looks Good to Me" = reviewer approval

## The Senior Principle

> **Reviewers should favor approving a CL once it is in a state where it definitely improves the overall code health of the system, even if the CL isn't perfect.**

There is no "perfect" code, only *better* code. Seek **continuous improvement**, not perfection — don't block a CL for days over polish. The one exception: never approve a CL that *worsens* code health (except an [emergency](references/emergencies.md)). Mark non-blocking polish with `Nit:`.

## What Reviewers Look For

- **Design** — well-designed, integrates with the system, belongs here
- **Functionality** — behaves as intended; watch edge cases, concurrency, UI impact
- **Complexity** — as simple as possible; beware **over-engineering** (solving future problems that aren't here yet)
- **Tests** — correct, useful, will actually fail when code breaks; in the same CL as the code
- **Naming** — clear, long enough to communicate, not too long
- **Comments** — explain *why*, not *what*; if code needs a *what* comment, simplify the code instead
- **Style** — follow the style guide (it is the authority); pure preferences are `Nit:` only
- **Documentation** — update READMEs/docs when build/test/usage changes
- **Every line** — actually read every human-written line you're assigned; if you can't understand it, ask

## Reviewer's Guide — Key Rules

1. **Speed** — respond within **one business day** max. Don't interrupt your own focused work; respond at a break point. Quick *responses* matter more than fast *whole-process*.
2. **Standard** — every CL must improve code health. Don't let "I'll clean it up later" pass — it rarely happens; insist on cleanup now (or a filed bug for surrounding issues).
3. **Navigate** — broad view (does the change & its description make sense?) → main file(s) first → rest in logical order. Send **major design problems immediately**, before reviewing the rest.
4. **Comments** — be kind, comment on the *code* not the *developer*, explain *why*. Label severity: `Nit:` / `Optional:` / `FYI:`.
5. **LGTM with comments** — approve while leaving minor/clear comments to unblock the author (esp. across time zones).
6. **Pushback** — first check if the author is right. If not, advocate with **principles and data, not opinions**; stay polite. Escalate (TL/manager) rather than let a CL stall.

## CL Author's Guide — Key Rules

1. **CL descriptions** — first line: short, standalone, imperative ("Delete X and replace with Y"), then a blank line. Body: *why*, context, tradeoffs, bug refs. "Fix bug" is not a description.
2. **Small CLs** — one self-contained change. Reviewed faster & more thoroughly, fewer bugs, easier to roll back. Split horizontally/vertically/by-file/stacked. Separate refactorings from behavior changes. Keep related tests in the same CL.
3. **Handling comments** — don't take it personally; never reply in anger. **Fix the code** (or add a code comment) rather than only replying in the tool. Think collaboratively: if you disagree, explain tradeoffs and ask.

## Emergencies

An emergency is a **small** CL that unblocks a major launch, fixes a production bug hurting users, closes a security hole, or handles a pressing legal issue. Only then relax quality bars for speed — and re-review thoroughly afterward. **Not** emergencies: wanting to ship this week vs. next, end-of-day Friday, soft deadlines, rolling back a build break. See [references/emergencies.md](references/emergencies.md).

## Reviewer Checklist

- [ ] Does the change make sense and have a good description?
- [ ] Is the overall **design** sound? (raise design issues *first, immediately*)
- [ ] Functionality good for users? Edge cases / concurrency / UI considered?
- [ ] Simpler than it could be? Any over-engineering?
- [ ] Correct, well-designed tests included?
- [ ] Clear names; comments explain *why*; style guide followed?
- [ ] Docs updated? Every assigned line read & understood?
- [ ] Did I note something the author did **well**?

## Author Checklist

- [ ] CL is **one self-contained thing** (split if large; refactor separately)
- [ ] First line short/standalone/imperative; body explains *why* + context
- [ ] Related tests included; build stays green after each CL
- [ ] Re-read the description before submitting — does it still match the CL?

## References — Load On Demand

The full Google guide is split per topic under `references/`. **Read only the file relevant to the task** with the Read tool (don't load all of them):

| When you need… | Read |
|----------------|------|
| The approval bar / resolving conflicts / principles | `references/standard.md` |
| Detailed "what to look for" (design, tests, every-line) | `references/looking-for.md` |
| How to sequence a multi-file review | `references/navigate.md` |
| Review speed, LGTM-with-comments, large CLs | `references/speed.md` |
| Wording review comments, severity labels, courtesy | `references/comments.md` |
| Handling author disagreement / "clean up later" | `references/pushback.md` |
| Writing CL/PR descriptions (good vs. bad examples) | `references/cl-descriptions.md` |
| Splitting big changes; what counts as "small" | `references/small-cls.md` |
| Receiving review feedback as an author | `references/handling-comments.md` |
| What does/doesn't qualify as an emergency | `references/emergencies.md` |
| High-level overview & picking reviewers | `references/overview.md` |
