## What each part does

- **Call session.** One WebSocket per call. Audio frames and keypad digits come in. Numbered audio chunks go out, with pause, resume and stop.
- **Voice detection.** Silero VAD marks each frame as speech or not.
- **Speech to text, and end of turn.** faster-whisper transcribes the audio so far again and again. A rule on silence and text ends the turn.
- **Agent.** A short loop with four tools. Read-back and the route to a person are rules in code.
- **Text to speech.** Piper, one sentence at a time, each cut into numbered chunks.
- **Barge-in check.** Part of the call session. It pauses playback when the caller speaks, then runs the recognizer on what they said.
- **Call log.** SQLite: calls, turns, stage timings, tool calls and events.

## What crosses each arrow

- **Caller to call session.** Audio frames, after the browser's echo cancellation.
- **Barge-in check to playback.** Pause first. Then stop on real words, or resume after a cough or an "uh-huh".
- **Barge-in check to agent.** A stop cancels the model's stream and cuts the history at the last word heard.
- **Desk tools to hand-off record.** A record of the call. No call is bridged.
