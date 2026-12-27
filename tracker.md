# Tracker

The next step is always the first unticked box. A box is ticked only when you can explain it, or when it works on a real task.

## Stage 1: Build the basic workflow

The skills are not decided yet. We design them together, starting from the problems they must solve. Each one is used on a real task as soon as it exists.

Problems to solve:

- The work drifts far from what was wanted
- The output is trusted without real checks
- Sessions get bloated and the thread is lost
- The same steps are asked for again and again

Steps:

- [ ] Decide together which skills and agents we need, and what each one does
- [ ] Build them one at a time
- [ ] Ship one real feature through the whole workflow

## Stage 2: Make it reliable

- [ ] Hooks for the rules that must never be missed
- [ ] First eval: does one of our skills really help?
- [ ] Rules for choosing a model and effort, based on what we saw

## Stage 3: Orchestrate

- [ ] Several agents reading in parallel
- [ ] Two agents building separate tasks in separate worktrees
- [ ] A loop that runs until a check passes
- [ ] A graph: several loops connected, with your approval in the middle

## Stage 4: A small factory

- [ ] One large task: planned, split up, built, reviewed and merged, with you only at the approval points
