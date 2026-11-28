## What it is

A voice support agent for a shop's customer desk. The caller speaks in the browser, the agent looks things up with tools and answers in speech, and it goes quiet when the caller talks over it.

## The problem

People who phone a line answered by a voice bot complain that it mishears them, is slow, talks over them, and stands between them and a person.

## How it works, in short

Audio from the caller streams to the server, where a voice detector marks speech. The audio so far is transcribed while the caller is still talking. The agent answers as text, and each finished sentence is turned into audio and sent back. If the caller speaks during playback, it pauses. Real words stop the answer, and the agent keeps only the part the caller heard. A cough or an "uh-huh" lets it carry on.

## What it covers

- Voice detection, end-of-turn detection and partial text
- An agent with four tools, and a hand-off record in place of a phone transfer
- Speech sent back sentence by sentence
- Interruption that pauses playback, then stops or resumes it
- A read-back before a spoken number is looked up, enforced in code
- A console with a log of every call and its stage timings

## At a glance

|           |                                                                                          |
| --------- | ---------------------------------------------------------------------------------------- |
| Input     | A caller's voice in the browser                                                          |
| Output    | A spoken answer, or a hand-off record                                                    |
| Stack     | Python, FastAPI, WebSockets, SQLite, Silero VAD, faster-whisper, Piper, Claude Haiku 5.5 |
| Judged by | Time to first audio, and time from interruption to silence                               |

## Measured

On 2026-11-27, over 20 scripted calls with Claude Haiku 5.5 and the real speech engines, with a synthetic caller, no GPU, and no network or phone line:

- First audio 1,377 ms after the caller stopped at the median and 2,272 ms at the 95th percentile
- Interruption to silence 209 ms at the median over 8 interruptions, none missed
- No wrong number acted on
- All 20 calls completed, the booking call counted from a re-run: in the first run Whisper misheard the caller's name
- The agent's own echo stopped its greeting in 7 of the 8 echo calls across the four runs on the real engines. The test did not count this as a false stop then

The echo was found and fixed on 2026-11-28. The twenty calls were run again on the real speech engines with the rule-based agent, before and after the fix. After it, the echo stopped none of the greetings in 8 echo calls, the twenty calls had no false stop, and all 8 interruptions were still caught. These test calls have one echo level and one echo delay, 150 ms.

Not measured yet: real voices, the echo in a real room, a network or phone line, and whether a model's policy answers stay within the help articles.

## Where it stands

Built and measured. The suite has 167 tests. The code is public on GitHub, and a replay of recorded calls is online.
