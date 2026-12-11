---
name: teach-back
description: Use when someone wants to check they understand code before trusting or merging it, especially code an agent wrote, or when they ask to be quizzed on a change.
---

# Teach-back

**They explain the code, you check it.** The goal is their understanding, so don't explain first: a summary they can nod along to proves nothing.

## Prepare

1. Find the slice: what they named, otherwise the branch diff from its merge base.
2. Read it, its callers and what it calls. For why it's this way, read the commits and PR discussion. Mark your inferences as inferences.
3. Pick the few things they must understand, based on why they're asking (merging, debugging, new to it). Put the depth there.
4. Find the one fact the change is safe because of.

## Ask

One question at a time, then wait:

- What does this do, and why is it needed?
- What calls it, what does it call, and which way does data flow?
- What could this break outside the diff?
- What input or state does it miss?
- What fact makes it safe, and how would you prove it?

Ask about this code. "What happens if the lookup returns nothing?" beats "How do you handle errors?"

## Read back

Restate their answer in a sentence or two, then say what matches the code and what doesn't, with `file:line`. If they're wrong, point at where to look and ask again later. If they ask you to just explain, give the smallest complete answer, then check it with a fresh question. Spoken, rambling answers are fine.

Where an answer can be settled by running something, run it.

## Finish

What's solid, what's shaky, what's unproven, and whether you'd merge on that understanding.

Informed by `teach` and `blast-radius` in [pstack](https://github.com/cursor/plugins/tree/main/pstack) by Lauren Tan (MIT, see `../unslop/LICENSE-pstack`).
