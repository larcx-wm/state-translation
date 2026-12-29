# Pass on what one model learned about a place

**Draft, written 28 December 2026. Nothing has been run.** The pass marks below are a first suggestion. Settle them, write "Frozen" with the time here, and only then look at any test result.

Status: Already being tested in a separate project

## The question
World model A has learned how one place behaves. If you translate that memory once, can a different world model B use it there better than A's saved records or one practice try of its own?

**Example.** A robot has pushed crates at one packing bench for weeks. The owner switches models, and the new one plans its first pushes well without replaying weeks of recordings.

## Before any code
1. Read CKT-WAM (https://arxiv.org/abs/2605.06247). It already passes one frozen robot world model's internal state to a different one, but for the current scene, not a place.
2. Compare this plan with the separate project already testing it. That project has its own plan, code and results, and none of them are copied here.

## The test
1. Use a simulated pushing task with hidden physics.
2. Model A builds a short summary of a new world. Train a small translator from A's summary to B's on other worlds.
3. Score how well B plans in the new world.

What gets compared:
- **Nothing.**
- **One practice try** of B's own.
- **A's saved records,** read directly by B.
- **The true physics numbers** (an upper limit).
- **The translated summary.**

Count the cost of each one, not just the score.

## Pass marks (draft)
1. **Works.** The translated summary beats nothing.
2. **Useful.** It beats both the saved records and one practice try, at the same cost or less.

"Beats" means the 95% interval of the difference stays above zero, resampling whole worlds, not single attempts. Any miss is reported as a miss.

## It's wrong if
It doesn't beat both the saved records and the one practice try.

## Where it can run
Yes. Similar tests already run there. This is an estimate, not measured.

## Not checked yet
- Whether LeMemoire's code is public. It already runs a memory on two small world models.

## Changes after this was written
None yet. Log each one with the time and the reason.
