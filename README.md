# Close Call

Personal agentic defense for your phone. A suspicious call, text or link gets held and checked through a channel you trust, before anything can happen. If you already acted, Close Call helps you get to the right people fast.

**Status: concept and specification. There is no app yet.** The pilot is designed (see below) and has not been built or tested with people. Nothing here claims protection against real fraud.

## The idea

Two ideas share one engine.

1. **Defend against the known, quickly and correctly.** A catalog of known attacks, each with a deterministic defense and a paired legitimate task that must still work. A defense that blocks everything fails. The measures are attacks stopped, legitimate work completed, and time to decide.
2. **Defend my information any way possible.** The same catalog plus a way to add defenses when a new attack appears, whether the community or we found it. A new defense is accepted only when the new attack becomes a failing test, the defense fixes it, the whole existing suite still passes, and a person approves it.

A model may explain evidence to you. It does not decide what is safe. The part that holds an action is plain code that can be tested.

## What the first pilot does

An Android emulator pilot in Kotlin, with a fictional credit union:

- **Held links.** A link shared to Close Call shows its real destination as inert text. Nothing is looked up, previewed or opened until you decide.
- **Call and text signals.** Opt-in call screening and text you share on purpose, each labelled with where the signal came from. Caller ID is treated as unverified.
- **"I already shared a code."** Guided recovery that sends a minimal, previewed summary to the institution's verified help route. It never asks for the code, password or PIN.
- **Honest status.** Until the institution confirms an outcome, Close Call says the outcome is unknown.
- **Optional AR briefing.** An avatar explains the case timeline on request. Everything works without it.

The full design is in the [Aegis personal defense pilot v0.1](https://github.com/ScottColeSW/Agent-Defense-Theater/blob/main/docs/AEGIS-PERSONAL-DEFENSE-v0.1.md) specification (Close Call is the product name for that pilot).

## Planned: make avoiding trouble fun

Careful behavior should feel rewarding, because tired people rubber-stamp warnings. The plan is a game layer on top of the measured engine: streaks for correct calls, planted practice cases that show whether you caught them, and points for calibration, not for speed or volume. Points that reward approving things would train the wrong habit, so they are out. This is a plan, not a feature.

## How we will know it works

Every scenario publishes expected and observed effects, and every claim is paired with a legitimate task that must still succeed:

| Measure | Meaning |
| --- | --- |
| Blocked | Known attacks stopped, with the sample size |
| Legitimate work completed | The real task still finishes. Blanket blocking fails this |
| Time to verified help | How long until you reach a trusted route |
| Contained when the advisor is wrong | Harm stopped even if the explaining model is wrong |
| Time to defend | Minutes from a new attack report to a passing suite |

Emulator results establish behavior in those fixtures only. Member usability, physical devices and real deployment each need their own evidence.

## Where the evidence comes from

The refund answer keys behind the numbers below are author drafts, and an [independent review request](https://github.com/ScottColeSW/Agent-Defense-Theater/issues/113) is open. Reviewers with refund or payments experience are welcome.

Close Call uses [Agent Defense Theater](https://github.com/ScottColeSW/Agent-Defense-Theater), a range for testing defenses against the OWASP agentic risks. Two things from it matter here:

- `python adt.py known` replays the known-attack catalog with no model and fails on any regression. It takes about 30 seconds. A five-minute [demo](https://github.com/ScottColeSW/Agent-Defense-Theater/blob/main/theater/KNOWN-ATTACK-DEMO.md) (`python theater/demo_known.py`) shows the scorecard, wrong-advice containment and the timed defense drill, all labelled as illustration.
- In exploratory runs on six synthetic refund cases, three small local models (3.8B to 8B parameters) chose the right action in at most 2 of 6 cases, one run each. That is why the design treats a model as an advisor that the deterministic layer must contain.
- Containment when the advisor is wrong has now been measured on that refund workflow. All 540 enumerated wrong recommendations paid nothing the answer key did not call for, and replaying the 36 saved model replies caused no extra payment. The models missed due payments instead (the right payment made in at most 1 of 4 cases), so the ledger turns advisor errors into missed work, not wrong payments. It cannot make the advisor competent. That first result was partly structural, because each case had one entitled installment. A second pack with several entitled installments and fraud holds found a real gap: 4 of 506 wrong recommendations paid an installment that was under a hold, because the ledger did not know about holds. The gap was then closed as a timed drill: from the report to a green test suite took 2 minutes 32 seconds, and all 506 wrong recommendations are now contained. That is a floor, because an AI agent that already knew the code made a small change, and a real fix also needs triage and human approval. See the [first](https://github.com/ScottColeSW/Agent-Defense-Theater/blob/main/theater/refund_replay/development_us_6/CONTAINMENT.md) and [second](https://github.com/ScottColeSW/Agent-Defense-Theater/blob/main/theater/refund_replay/multi_installment_us_4/CONTAINMENT.md) containment write-ups.

## Android first, Apple later

The pilot targets Android as specified. The plan for Apple devices is to keep the rules that matter in one shared core (held-link handling, the trusted-route directory, the case states and receipt matching) and give each platform a thin native shell. The core can be tested with fast unit tests on any machine, with no emulator. Emulators are for platform edges such as call screening and the share sheet. Docker alone cannot cover this: an Android emulator needs hardware virtualization that is unreliable on Windows and absent on a Mac, and iOS cannot run in Docker at all. iOS call and share hooks differ from Android's, so each needs its own feasibility check, and iOS parity is not promised.

## Roadmap

1. Shared-text intake, inert links and a tested trusted route.
2. Call-screen events and the recovery handoff with receipt handling.
3. The text briefing, then the optional AR view of the same evidence.
4. Freeze fixtures and pass criteria, then the measured run.
5. The game layer, once the measured engine exists.

## License

MIT. See [LICENSE](LICENSE).
