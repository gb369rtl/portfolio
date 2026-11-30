## A turn, step by step

1. **Capture.** The browser records the microphone with echo cancellation on and sends small audio frames over a WebSocket.
2. **Voice detection.** A voice detector (Silero VAD) marks each frame as speech or not.
3. **Partial transcript.** Whisper is not a streaming model, so faster-whisper transcribes the audio so far again, a few times a second. Text that stays the same across two passes is treated as settled.
4. **End of turn.** The turn ends after 550 ms of silence when the words read as finished, and after 1,400 ms when they trail off on an "and" or a "so". If the caller carries on before the agent has spoken, the turn reopens.
5. **Agent.** The agent receives the turn. It may call a tool, and says a short bridge line when a lookup starts. It streams its answer as text.
6. **Read-back.** A spoken order number, or a booking's name and date, is read back first. The lookup does not run until the caller gives a clear yes. That is a rule in code, not in the prompt. A number keyed in on the keypad skips it.
7. **Speech.** Each finished sentence goes to text-to-speech (Piper) and is streamed back in numbered chunks. The browser plays them and reports how much of each has played.
8. **Interruption.** About 200 ms of caller speech during playback pauses it. Words, or more talking, stop the answer and cancel the model's remaining output. A cough or an "uh-huh" resumes it.
9. **Memory.** The history keeps an interrupted answer only up to the last whole word the caller heard. If it kept the whole answer, the agent would refer to things the caller never heard.
10. **Hand-off.** Asking for a person works at any point, in code, before the model is asked. It files a record of the call. No phone line is bridged.

## The time budget for one answer

The budget is 1.5 seconds from the end of speech to the first audio. These times were measured on 2026-11-25 on a laptop CPU with the real speech engines, over 50 answers in 20 scripted calls. The caller was a synthetic voice, the agent a rule-based stand-in set to 400 ms, and there was no network or phone line.

| Stage                                        | Median       | 95th percentile |
| -------------------------------------------- | ------------ | --------------- |
| Waiting for the end of the turn              | 585 ms       | 826 ms          |
| Final transcript, faster-whisper `base.en`   | 112 ms       | 635 ms          |
| First text from the stand-in agent           | 401 ms       | 401 ms          |
| Speech for the first sentence, Piper         | 49 ms        | 89 ms           |
| **End of speech to first audio, 49 answers** | **1,279 ms** | **1,723 ms**    |
| **Interruption to silence, 8 interruptions** | **193 ms**   | **289 ms**      |

37 of the 49 answers started inside the budget. A real model is slower to its first text: on 2026-11-27, on a server CPU over the same 20 calls, Claude Haiku 5.5 took 760 ms at the median and 1,437 ms at the 95th percentile, and first audio came at 1,377 ms and 2,272 ms. The caller was again synthetic, with no network or phone line.

## The tools the agent has

| Tool            | What it does                                             |
| --------------- | -------------------------------------------------------- |
| lookup_order    | Order status by number, once the caller has confirmed it |
| find_booking    | A booking by name and date, after the same read-back     |
| search_articles | The help article that answers a question, or none        |
| transfer        | Files a hand-off record for a person. No call is bridged |

## What it keeps

| Table      | Fields                                                         |
| ---------- | -------------------------------------------------------------- |
| calls      | started, ended, how it ended, which engines and agent          |
| turns      | caller text, agent text, the text the caller heard, read-backs |
| timings    | one row per stage per turn, in milliseconds                    |
| tool_calls | tool, arguments, result, milliseconds, status                  |
| events     | each pause, stop and resume, with its time                     |

## Decisions, and what I turned down

- **Stream every stage.** Waiting for a whole transcript and then a whole answer makes a call feel dead.
- **Speak by the sentence.** A sentence is the smallest unit that still sounds natural, and it is easy to cancel.
- **Pause first, decide second.** A cough or an "uh-huh" should not end the answer, so speech pauses playback and the words decide. A murmur the recognizer writes as other words still stops it.
- **Echo cancellation is not enough.** In the first passes over the test calls, with a simulated echo, stand-in engines and the rule-based agent, the agent paused on its own voice 61 and 45 times in the two echo calls. A check against the level being played took both to 0 in the run of 2026-11-20, on a laptop CPU with no real microphone or network. On the real speech engines it did not hold at the start of a call: the echo stopped the greeting in 7 of the 8 echo calls on 2026-11-27. An echo comes back a little after its audio plays, and the check had compared it with the audio playing by then, which could be quieter. Since 2026-11-28 each frame is also compared with the loudest audio of the last 500 ms. After that fix the echo stopped no greeting in 8 echo calls on the real engines, in test calls whose echo comes back 150 ms late.
- **Read back numbers, in code.** Speech gets identifiers wrong too often to act on one unconfirmed. I first met this in Pay Bot, which takes spoken requests. No wrong number was acted on in any run of the 20 scripted calls, all with a synthetic caller.
- **Local speech models, with stand-ins.** The audio does not leave the server. With no model files, stand-ins run the same pipeline, and the console says so. The agent's model is hosted, Claude Haiku 5.5, or a rule-based stand-in.
- **I turned down a hosted voice framework for this build.** In production I would likely use one. Here the point is to own and measure every stage.

## When things go wrong

| What happens                            | What the agent does                          |
| --------------------------------------- | -------------------------------------------- |
| The transcript is uncertain             | Asks the caller to repeat. It does not guess |
| A spoken number keeps failing           | Offers the keypad                            |
| No help article answers the question    | Says it does not know and offers a person    |
| A tool fails                            | Apologizes once and offers a hand-off        |
| Noise keeps opening turns with no words | The detection threshold rises for that call  |
| The caller says nothing                 | One prompt, then a polite end                |
