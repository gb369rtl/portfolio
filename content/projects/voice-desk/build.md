## Build order

1. Audio framing, and the speech engines behind small interfaces
2. The agent, its four tools and the read-back rule
3. The call session: turns, speech by the sentence, barge-in, memory of what was heard
4. Scripted test calls with a simulated caller and phone, then the console
5. The test calls on the real speech engines
6. The call log, a Docker image and CI
7. The hand-off record, the keypad, and answers only from help articles
8. The test calls with real models

## How it is tested

The suite has 167 tests. Several are whole calls run in real time. The five tests of the real speech engines skip when the model files are not there. CI runs the suite, and builds and starts the Docker image.

## How it is measured

A set of 20 scripted calls with 8 interruptions among them. A simulated caller speaks each call into a real call session in real time, and a simulated phone plays the agent's audio. Time to first audio runs from the caller's last speech sample to the phone starting to play.

## Results

Every figure is from those 20 calls with a synthetic caller, on a CPU with no GPU, with no network or phone line. Real speech is Silero VAD, faster-whisper `base.en` and Piper. The stand-in agent is rule-based, with a fixed 400 ms to its first text. The end of a turn is judged by silence plus text unless a row says otherwise.

On a laptop with the stand-in agent, first audio came at 988 ms median and 1,003 ms at the 95th percentile over 51 answers on stand-in speech (2026-11-20), and at 1,279 ms and 1,723 ms over 49 answers on real speech (2026-11-25). Interruption to silence was 198 ms and 193 ms at the median, over 8 interruptions each. Both runs completed 19 of 20 calls, and the second had 1 false stop.

On a server on 2026-11-27, eight runs:

| Speech                | Agent                    | First audio, median / 95th, ms | Interruption to silence, median of 8, ms | Calls completed |
| --------------------- | ------------------------ | ------------------------------ | ---------------------------------------- | --------------- |
| Stand-ins             | Stand-in                 | 992 / 995                      | 193                                      | 20 of 20        |
| Stand-ins             | Claude Haiku 5.5, low    | 1,364 / 2,005                  | 193                                      | 20 of 20        |
| Stand-ins             | Claude Opus 5.5, low     | 1,504 / 2,496                  | 193                                      | 19 of 20        |
| Stand-ins             | Claude Opus 5.5, default | 1,539 / 2,501                  | 192                                      | 20 of 20        |
| Real                  | Stand-in                 | 1,056 / 1,185                  | 224                                      | 19 of 20        |
| Real, Smart Turn v3.2 | Stand-in                 | 1,076 / 1,282                  | 208                                      | 19 of 20        |
| Real, silence only    | Stand-in                 | 1,090 / 1,184                  | 209                                      | 20 of 20        |
| Real                  | Claude Haiku 5.5, low    | 1,377 / 2,272                  | 209                                      | 20 of 20        |

"Low" and "default" are the model's effort. No interruption was missed and no wrong number was acted on in any run. The booking call failed in all eight server runs: in five on a bug introduced that day, since fixed, and in three on the real engines because Whisper misheard the caller's name. After the fix the booking call was run again alone in each configuration, and the last column counts that re-run.

**The echo stopped the greeting.** Reading the calls back on 2026-11-28 showed that on the real speech engines the agent's own echo stopped its greeting in 7 of the 8 echo calls across the four runs. Whisper wrote the echo as words, and the double-talk check did not hold it back at the start of the call. The test then counted a false stop only after a cough or a backchannel, so these are not in the table. On the stand-in engines the echo paused nothing.

**The cause, and the fix.** An echo reaches the microphone a little after its audio plays. The check compared it with the audio playing at that moment, which after a loud word can be quieter, so the echo passed for the caller. In the test calls only the greeting's echo came back late. Now every echo call sends its echo 150 ms late, a false stop is any stop that no interruption caused, and the check also compares each frame with the loudest audio played in the last 500 ms.

The twenty calls ran again on 2026-11-28 on the real speech engines with the rule-based agent, before and after the fix, both with the late echo and the new count. Other work was running on the server, so these are counts only, with no times.

| Counted                                             | Before the fix | After the fix |
| --------------------------------------------------- | -------------- | ------------- |
| False stops in the twenty calls                     | 18             | 0             |
| Greetings stopped by the echo, 8 echo calls         | 5 of 8         | 0 of 8        |
| Echo stops in three more runs of the two echo calls | 32, 24, 26     | 0, 0, 0       |
| Interruptions caught                                | 8 of 8         | 8 of 8        |
| Wrong numbers acted on                              | 0              | 0             |
| Calls completed                                     | 19 of 20       | 19 of 20      |

The call not completed is the booking call: Whisper misheard the name, as before. The echo in these calls has one level, 22 dB below the agent's voice, and one delay. The check allows for an echo up to about 400 ms late. The speech is synthetic.

## Not measured yet

- Real recorded audio: a microphone, the browser's own echo cancellation, accents
- The echo in a real room, and an echo more than about 400 ms late, as some Bluetooth headsets have
- Network time and a real phone line
- The other providers' models
- Whether a model's policy answers stay within the help articles

## Not built

- A phone line, and a transfer that reaches a person. A hand-off files a record
- A second way in for names. Spelling one out was tried offline and was not reliable
- Booking changes and account questions
- A second language
