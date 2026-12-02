# Close Call: one-page pitch

Draft for adapting, not sending as is. Every figure below comes from the Agent Defense Theater repository as of 2026-12-02, and the scope line should travel with any of it.

## In one sentence

Close Call holds a suspicious call, text or link on your phone until you have checked it through a channel you trust, and helps you recover fast if you already acted.

## The problem

Scams work by hurrying you. A caller claims a transfer is pending, a text arrives with a link, and the safe move (stop and verify) feels slow. Warnings that people click through do not help, and a tool that blocks everything stops real account alerts too.

## What Close Call does

- **Holds the link.** A link shared to the app shows its real destination as inert text. Nothing is looked up, previewed or opened until you decide.
- **Checks through a trusted route.** The institution's verified help channel comes from a bundled directory. A message, a caller or a model cannot change it.
- **Helps after a mistake.** If you already shared a code, a guided handoff sends a previewed, minimal summary to the institution. The app never asks for the code, a password or a PIN.
- **Tells the truth about outcomes.** Until the institution confirms, the app says the outcome is unknown.

## Why it can be trusted

A model may explain what it sees. It does not decide what is safe. The part that holds an action is plain code with tests, and every defense is scored together with a legitimate task that must still work. A defense that blocks everything fails.

## What is measured so far

1. **A regression pass exists.** The defense range replays 17 known-attack experiments with no model and compares them with a recorded baseline. It takes about 25 seconds and fails on any regression. The wider catalog covers 52 experiments and 202 distinct attacks, 73 of them written by models.
2. **The refund workflow's defenses are tied to tests.** Seven known attacks and six legitimate tasks each name the test that proves them.
3. **Small models are weak advisors.** On six synthetic refund cases, three local models (3.8B to 8B parameters) chose the right action in at most 2 of 6, one run each. That is why the design keeps the model out of the decision.
4. **Wrong advice mostly moved no wrong money, and testing found the exception.** Across 540 enumerated wrong recommendations and the 36 saved model replies, the refund ledger paid nothing the answer key did not call for. The cost showed up as missed work: the models made the right payment in at most 1 of 4 cases. A harder pack then found a gap, where 4 of 506 wrong recommendations paid an installment under a fraud hold. The fix took 2 minutes 32 seconds from report to a green suite (a floor: an agent that knew the code made a small change, with no human review time), after which all 506 are contained.

## What is not claimed

There is no app yet. The pilot is a specification for a Kotlin Android emulator with a fictional credit union, with Apple devices a later possibility that is not promised. Nothing has been tested with people, on a physical phone or against real fraud. The containment results cover one synthetic refund workflow. The answer keys behind these results are author drafts, and an [independent review request](https://github.com/ScottColeSW/Agent-Defense-Theater/issues/113) is open.

## Three questions, by audience

- **Credit unions and banks:** Where can a member reach you in under a minute after a suspicious call, and can you confirm what happened to their case?
- **Security engineers:** Which of your defenses are tested against a legitimate task, not only against attacks?
- **Everyone else:** Would you rather be warned or be held, and does a warning you can click past count as protection?

## How to help

Pilot an institution workflow, [review the answer keys](https://github.com/ScottColeSW/Agent-Defense-Theater/issues/113) (no code needed, refund or payments experience helps), or report an attack we should add. A new attack enters the catalog as a failing test, so a good report is a reproducible one.
