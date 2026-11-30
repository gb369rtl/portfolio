## The problem

A caller wants to know where an order is. The bot answers after a long pause, starts reading out a policy, and cannot be stopped. The caller gives up and asks for a person, which is what the bot was meant to prevent.

## Who it is for

Support teams with simple, repeated calls: order status, booking times, and questions a help article answers.

## How someone uses it

A caller asks where their order is and gives a number. The agent reads the number back and looks it up only after a clear yes. Part way through the answer the caller says the number was wrong. The answer stops, and the agent reads the new number back. Asking for a person works at any point, and the hand-off carries a record, so the caller need not repeat it.

## In scope

- English only
- A hand-off record for a person
- A greeting that says the caller is talking to an AI

## Left out on purpose

- Taking payments by voice
- Outbound calls

No phone line is built. A hand-off files a record and bridges no call.

## How success is judged

- Time to first audio, and how fast it goes quiet when interrupted
- Calls completed: the right answer spoken, or a hand-off when one was expected
- Wrong numbers acted on, which should be none

The measured results are on the Build tab.

## Risks

| Risk                                | What stands in the way                                                                                                                                                                                             |
| ----------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Mishearing a number or a name       | Read-back before the lookup, in code, and a keypad for numbers                                                                                                                                                     |
| The agent interrupting itself       | Echo cancellation and a level check that allows for a late echo. On the real engines the echo stopped the greeting in 7 of 8 echo calls, and after the fix of 2026-11-28 in none of 8. A real room is not measured |
| Cutting the caller off mid-sentence | End-of-turn detection that reads the text, not only the silence                                                                                                                                                    |
| A slow answer                       | Every stage timed on every call. The slow tail is not solved                                                                                                                                                       |
| A made-up policy                    | Policy answers only from a help article that answers it                                                                                                                                                            |

## What already exists

Pipecat and LiveKit Agents are open frameworks for this, and there are hosted platforms. This build goes without them on purpose, so that each stage's delay is something I measured and can explain. Pipecat's Smart Turn model is an optional end-of-turn rule.
