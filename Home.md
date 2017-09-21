# Welcome to the minutes wiki! 🎤 

minutes is a standalone API for audio speaker diaratization. 

> Speaker diarisation (or diarization) process partitioning an input audio stream into homogeneous segments according to the speaker identity" - [Wikipedia](https://en.wikipedia.org/wiki/Speaker_diarisation).

## 👉 Input

As input, minutes accepts an audio recording of a conversation including `n` speakers.

## 👈 Output

As output, minutes produces a JSON transcription of the conversation. Each phrase `c` in the conversation is keyed by both it's speaker `i` in `0..n-1`, and its timestamp `t`.