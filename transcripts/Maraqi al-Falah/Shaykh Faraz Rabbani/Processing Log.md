# Processing Log: Maraqi al-Falah Sharh Nur al-Idah (Intermediate Islamic Law: Worship)

Notes on how this series was processed. `protokoll.py` generates the table; the text around it is written by hand.

## Setup

- Recordings: YouTube playlist (SeekersGuidance), mp3 via yt-dlp. yt-dlp got HTTP 403 after 15 files; Talip downloaded the playlist himself, and the files were matched to playlist positions by title and length (all 173) and renamed to `NNN - <title> [<id>].mp3`.
- Whisper large-v3 (faster-whisper 1.2.1), beam 5, word timestamps, `condition_on_previous_text` off, no VAD, no hotwords, language `auto` (English teaching with Arabic text read aloud).
- Machines: Runpod community cloud (RTX 4090 and 3090, `float16`, two Whisper processes per GPU; about 1.8 USD) for 149 lessons and Kaggle (2x T4, `float16`) for 61, 63, 65-86 after one pod hit its USD limit. Results of all machines land in `Whisper`; `runs.jsonl` records machine and compute type.
- Language repair: with `auto`, Whisper sometimes writes English speech as Arabic. `repair_language.py` (language detected again per 10-s piece, English pieces transcribed again as English, on the local GPU), then `review_language.py --apply` (puts back passages where the teacher really read Arabic), then `consolidate_whisper.py`.
- Second runs for lessons with in-line loops: Kaggle T4, `int8_float16` (the first runs were float16), merged word by word with `merge_whisper.py`, then the language repair again on the merged text.

## Timeline
- 2026-12-13 20:32 (local): Lessons 1-86 and 87-173 on two Runpod pods (RTX 4090 and 3090, community). The 4090 pod hit its 1.00 USD limit after 62 of 86 lessons; 61, 63, 65-86 moved to Kaggle. Lessons 87-173 done for about 0.82 USD. Flagged: 35-49 (and 9, 36) with 'you' written every 30 s during the class break (silence, no speech lost); 4, 5, 6, 14, 26, 31, 136 with in-line word loops: second runs on Kaggle (int8_float16).
- 2026-12-13 22:09 (local): Lessons 61, 63, 65-86 on Kaggle (2x T4, float16), none flagged. All 173 lessons transcribed.
- 2026-12-13 23:15 (local): Language repair (repair_language, review_language --apply: 155 passages reverted) consolidated for 84 lessons. Second runs merged for 4, 5, 6, 14, 26, 31, 136 (all OK after merging; their language repair is run again afterwards).
- 2026-12-13 23:50 (local): Language repair for 61, 63, 65-86 and for the merged 4, 5, 6, 14, 26, 31, 136 consolidated. Flagged: 8, 9, 11, 35-49 (see Problems).

## Problems and Findings

- Lessons 9 and 35-49 are recordings of a whole session with a class break: during the break (silence or room noise) Whisper writes 'you' about every 30 s, up to 42 lines in a row. No speech is lost there; the lines are left as they are and stay flagged by `validate.py`.
- Lessons 4, 5, 6, 14, 26, 31, 136 had in-line word loops; merged with a second run (Kaggle, int8_float16) all seven pass validation. Lessons 8 and 11 stay flagged for small things ('Thank you.' a few times, 9 words in other scripts).
- Rough content check (2026-12-13): sampled passages of lessons 10, 100, 160 match their titles (istinja, the traveller's prayer, i'tikaf); the matn of Nur al-Idah and Maraqi al-Falah is read in Arabic and appears in Arabic script, the explanation in English.
- Hanafi fiqh: not a Shafi'i source.

## Per Lesson

<!-- TABLE START -->
**Generated from the files (do not edit; the sections above are written by hand):**

- Whisper on **kaggle-t4** (float16): 10 lessons, 2026-12-13 to 2026-12-13, mean runtime 6.0 min
- Whisper on **kaggle-t4** (int8_float16): 3 lessons, 2026-12-13 to 2026-12-13, mean runtime 7.2 min
- Whisper on **local** (int8_float32): 96 lessons, 2026-12-13 to 2026-12-13, mean runtime 1.2 min
- Whisper on **runpod-3090** (float16): 52 lessons, 2026-12-13 to 2026-12-13, mean runtime 4.3 min
- Whisper on **runpod-4090** (float16): 12 lessons, 2026-12-13 to 2026-12-13, mean runtime 4.9 min
- Model large-v3; language setting auto; without VAD; hotwords per lesson 0 to 0
- `Whisper`: 173 transcripts in the text folder, 278 raw data files in OneDrive (`Transcripts\Whisper\Raw Data`)
- `Whisper (original)`: 0 transcripts in the text folder, 113 raw data files in OneDrive (`Transcripts\Whisper (original)\Raw Data`)
- `Whisper (second run)`: 0 transcripts in the text folder, 7 raw data files in OneDrive (`Transcripts\Whisper (second run)\Raw Data`)

| No. | Audio | ElevenLabs | Whisper run | Runtime | Words | Words/min | Confidence | Check | Combined | English |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 105 min |  | 2026-12-13 20:48, without VAD | 0.2 min | 12150 | 116 | 0.91 | OK |  |  |
| 2 | 104 min |  | 2026-12-13 20:50, without VAD | 2.2 min | 12783 | 123 | 0.90 | OK |  |  |
| 3 | 79 min |  | not recorded | not recorded | 8183 | 103 | 0.86 | OK |  |  |
| 4 | 88 min |  | not recorded | not recorded | 9895 | 112 | 0.87 | OK |  |  |
| 5 | 102 min |  | not recorded | not recorded | 10856 | 106 | 0.86 | OK |  |  |
| 6 | 85 min |  | not recorded | not recorded | 9463 | 111 | 0.87 | OK |  |  |
| 7 | 69 min |  | 2026-12-13 21:20, without VAD | 2.0 min | 7355 | 106 | 0.88 | OK |  |  |
| 8 | 96 min |  | not recorded | not recorded | 8590 | 90 | 0.87 | FLAGGED: 9 words in other scripts, first at 68.0 min |  |  |
| 9 | 113 min |  | 2026-12-13 21:37, without VAD | 8.6 min | 9783 | 87 | 0.85 | FLAGGED: 1-word loop 12x at 41.6 min; 10 words without duration at 62.3 min |  |  |
| 10 | 102 min |  | not recorded | not recorded | 11017 | 108 | 0.87 | OK |  |  |
| 11 | 113 min |  | not recorded | not recorded | 10617 | 94 | 0.87 | FLAGGED: 1-word loop 13x at 57.3 min |  |  |
| 12 | 84 min |  | not recorded | not recorded | 7887 | 94 | 0.88 | OK |  |  |
| 13 | 68 min |  | not recorded | not recorded | 7119 | 105 | 0.85 | OK |  |  |
| 14 | 89 min |  | 2026-12-13 23:48, without VAD | 0.3 min | 8606 | 97 | 0.86 | OK |  |  |
| 15 | 57 min |  | not recorded | not recorded | 5705 | 100 | 0.91 | OK |  |  |
| 16 | 80 min |  | 2026-12-13 16:44, without VAD, runpod-4090 | 4.0 min | 8676 | 108 | 0.91 | OK |  |  |
| 17 | 119 min |  | 2026-12-13 16:50, without VAD, runpod-4090 | 6.2 min | 12484 | 105 | 0.91 | OK |  |  |
| 18 | 69 min |  | not recorded | not recorded | 6834 | 99 | 0.92 | OK |  |  |
| 19 | 103 min |  | not recorded | not recorded | 10047 | 98 | 0.85 | OK |  |  |
| 20 | 85 min |  | not recorded | not recorded | 8135 | 96 | 0.91 | OK |  |  |
| 21 | 100 min |  | not recorded | not recorded | 9976 | 100 | 0.90 | OK |  |  |
| 22 | 86 min |  | not recorded | not recorded | 8066 | 94 | 0.91 | OK |  |  |
| 23 | 130 min |  | 2026-12-13 22:21, without VAD | 0.3 min | 12745 | 98 | 0.90 | OK |  |  |
| 24 | 92 min |  | not recorded | not recorded | 8336 | 91 | 0.83 | OK |  |  |
| 25 | 115 min |  | not recorded | not recorded | 11488 | 100 | 0.88 | OK |  |  |
| 26 | 113 min |  | not recorded | not recorded | 12371 | 109 | 0.85 | OK |  |  |
| 27 | 109 min |  | not recorded | not recorded | 11288 | 103 | 0.86 | OK |  |  |
| 28 | 82 min |  | 2026-12-13 17:11, without VAD, runpod-4090 | 4.1 min | 8116 | 99 | 0.91 | OK |  |  |
| 29 | 113 min |  | not recorded | not recorded | 10996 | 97 | 0.85 | OK |  |  |
| 30 | 108 min |  | 2026-12-13 17:17, without VAD, runpod-4090 | 5.8 min | 10849 | 100 | 0.90 | OK |  |  |
| 31 | 104 min |  | not recorded | not recorded | 10449 | 101 | 0.90 | OK |  |  |
| 32 | 68 min |  | not recorded | not recorded | 6636 | 97 | 0.89 | OK |  |  |
| 33 | 79 min |  | not recorded | not recorded | 7107 | 90 | 0.93 | OK |  |  |
| 34 | 79 min |  | not recorded | not recorded | 7091 | 90 | 0.93 | OK |  |  |
| 35 | 121 min |  | 2026-12-13 22:39, without VAD | 0.8 min | 10197 | 84 | 0.91 | FLAGGED: 1-word loop 26x at 12.5 min; 2-word loop 13x at 12.0 min; 3-word loop 8x at 10.5 min |  |  |
| 36 | 56 min |  | 2026-12-13 22:40, without VAD | 0.3 min | 4926 | 87 | 0.90 | FLAGGED: 1-word loop 11x at 5.0 min |  |  |
| 37 | 113 min |  | not recorded | not recorded | 10948 | 97 | 0.91 | OK |  |  |
| 38 | 126 min |  | 2026-12-13 22:40, without VAD | 0.3 min | 12558 | 100 | 0.92 | FLAGGED: 1-word loop 26x at 43.9 min; 2-word loop 13x at 43.4 min; 3-word loop 8x at 42.4 min |  |  |
| 39 | 136 min |  | not recorded | not recorded | 12464 | 92 | 0.90 | FLAGGED: 1-word loop 15x at 42.6 min; 2-word loop 7x at 42.1 min |  |  |
| 40 | 128 min |  | not recorded | not recorded | 11461 | 89 | 0.90 | FLAGGED: 1-word loop 28x at 56.1 min; 2-word loop 14x at 55.6 min; 3-word loop 9x at 54.6 min |  |  |
| 41 | 104 min |  | 2026-12-13 22:42, without VAD | 0.2 min | 9627 | 93 | 0.91 | FLAGGED: 1-word loop 16x at 49.4 min; 2-word loop 8x at 48.9 min |  |  |
| 42 | 77 min |  | 2026-12-13 17:45, without VAD, runpod-4090 | 3.4 min | 6743 | 88 | 0.92 | FLAGGED: segment repeated 30x; 1-word loop 30x at 42.6 min; 2-word loop 15x at 42.1 min; 3-word loop 10x at 41.6 min |  |  |
| 43 | 122 min |  | 2026-12-13 22:42, without VAD | 0.3 min | 10510 | 86 | 0.91 | FLAGGED: 1-word loop 42x at 59.1 min; 2-word loop 21x at 58.6 min; 3-word loop 14x at 58.1 min |  |  |
| 44 | 149 min |  | 2026-12-13 17:52, without VAD, runpod-4090 | 7.5 min | 15349 | 103 | 0.91 | FLAGGED: segment repeated 25x; 1-word loop 25x at 74.8 min; 2-word loop 12x at 73.8 min; 3-word loop 8x at 73.8 min |  |  |
| 45 | 142 min |  | 2026-12-13 18:10, without VAD, runpod-4090 | 7.4 min | 15868 | 112 | 0.92 | FLAGGED: segment repeated 16x; 1-word loop 16x at 67.1 min; 2-word loop 8x at 66.6 min |  |  |
| 46 | 135 min |  | not recorded | not recorded | 12884 | 96 | 0.90 | FLAGGED: 1-word loop 29x at 53.1 min; 2-word loop 14x at 52.1 min; 3-word loop 9x at 52.1 min |  |  |
| 47 | 153 min |  | not recorded | not recorded | 14995 | 98 | 0.90 | FLAGGED: 1-word loop 24x at 83.7 min; 2-word loop 12x at 83.2 min; 3-word loop 8x at 82.7 min |  |  |
| 48 | 124 min |  | not recorded | not recorded | 11334 | 91 | 0.88 | FLAGGED: 1-word loop 23x at 53.7 min; 2-word loop 11x at 53.2 min; 3-word loop 7x at 51.7 min |  |  |
| 49 | 112 min |  | not recorded | not recorded | 9664 | 86 | 0.88 | FLAGGED: 1-word loop 19x at 85.9 min; 2-word loop 9x at 85.4 min; 3-word loop 6x at 84.4 min |  |  |
| 50 | 96 min |  | 2026-12-13 18:10, without VAD, runpod-4090 | 4.7 min | 10007 | 105 | 0.91 | OK |  |  |
| 51 | 103 min |  | 2026-12-13 18:27, without VAD, runpod-4090 | 5.3 min | 10990 | 107 | 0.91 | OK |  |  |
| 52 | 78 min |  | 2026-12-13 22:46, without VAD | 0.4 min | 8526 | 110 | 0.90 | OK |  |  |
| 53 | 80 min |  | not recorded | not recorded | 8266 | 103 | 0.90 | OK |  |  |
| 54 | 109 min |  | 2026-12-13 18:20, without VAD, runpod-4090 | 5.6 min | 11689 | 107 | 0.91 | OK |  |  |
| 55 | 95 min |  | 2026-12-13 22:47, without VAD | 0.5 min | 8699 | 92 | 0.89 | OK |  |  |
| 56 | 96 min |  | not recorded | not recorded | 9806 | 103 | 0.92 | OK |  |  |
| 57 | 44 min |  | 2026-12-13 18:39, without VAD, runpod-4090 | 2.4 min | 5061 | 114 | 0.92 | OK |  |  |
| 58 | 45 min |  | 2026-12-13 18:27, without VAD, runpod-4090 | 2.5 min | 5261 | 117 | 0.92 | OK |  |  |
| 59 | 79 min |  | not recorded | not recorded | 7045 | 89 | 0.88 | OK |  |  |
| 60 | 111 min |  | 2026-12-13 22:50, without VAD | 0.9 min | 12396 | 111 | 0.92 | OK |  |  |
| 61 | 93 min |  | 2026-12-13 19:52, without VAD, kaggle-t4 | 7.8 min | 9503 | 102 | 0.91 | OK |  |  |
| 62 | 127 min |  | 2026-12-13 22:51, without VAD | 1.1 min | 13611 | 107 | 0.89 | OK |  |  |
| 63 | 73 min |  | 2026-12-13 23:36, without VAD | 0.5 min | 7912 | 108 | 0.93 | OK |  |  |
| 64 | 83 min |  | not recorded | not recorded | 8754 | 105 | 0.91 | OK |  |  |
| 65 | 64 min |  | 2026-12-13 19:57, without VAD, kaggle-t4 | 5.4 min | 7050 | 110 | 0.91 | OK |  |  |
| 66 | 82 min |  | not recorded | not recorded | 8101 | 99 | 0.91 | OK |  |  |
| 67 | 89 min |  | not recorded | not recorded | 9892 | 112 | 0.91 | OK |  |  |
| 68 | 101 min |  | not recorded | not recorded | 11081 | 110 | 0.91 | OK |  |  |
| 69 | 93 min |  | 2026-12-13 20:15, without VAD, kaggle-t4 | 8.1 min | 9713 | 105 | 0.91 | OK |  |  |
| 70 | 55 min |  | 2026-12-13 23:41, without VAD | 0.4 min | 5514 | 101 | 0.92 | OK |  |  |
| 71 | 115 min |  | 2026-12-13 23:41, without VAD | 0.4 min | 13163 | 115 | 0.92 | OK |  |  |
| 72 | 82 min |  | 2026-12-13 20:17, without VAD, kaggle-t4 | 6.2 min | 8457 | 103 | 0.92 | OK |  |  |
| 73 | 81 min |  | 2026-12-13 23:42, without VAD | 0.2 min | 8082 | 100 | 0.91 | OK |  |  |
| 74 | 98 min |  | not recorded | not recorded | 10511 | 107 | 0.92 | OK |  |  |
| 75 | 83 min |  | not recorded | not recorded | 8645 | 104 | 0.92 | OK |  |  |
| 76 | 99 min |  | not recorded | not recorded | 9948 | 100 | 0.91 | OK |  |  |
| 77 | 44 min |  | 2026-12-13 20:41, without VAD, kaggle-t4 | 3.6 min | 4406 | 100 | 0.90 | OK |  |  |
| 78 | 62 min |  | not recorded | not recorded | 6029 | 98 | 0.92 | OK |  |  |
| 79 | 78 min |  | not recorded | not recorded | 8532 | 109 | 0.91 | OK |  |  |
| 80 | 76 min |  | 2026-12-13 23:45, without VAD | 0.3 min | 7388 | 97 | 0.91 | OK |  |  |
| 81 | 84 min |  | 2026-12-13 20:56, without VAD, kaggle-t4 | 7.6 min | 8534 | 101 | 0.92 | OK |  |  |
| 82 | 72 min |  | 2026-12-13 23:45, without VAD | 0.2 min | 7611 | 106 | 0.92 | OK |  |  |
| 83 | 58 min |  | 2026-12-13 21:01, without VAD, kaggle-t4 | 5.0 min | 5998 | 104 | 0.91 | OK |  |  |
| 84 | 75 min |  | 2026-12-13 20:56, without VAD, kaggle-t4 | 6.2 min | 7775 | 103 | 0.92 | OK |  |  |
| 85 | 80 min |  | 2026-12-13 21:07, without VAD, kaggle-t4 | 5.9 min | 8678 | 108 | 0.92 | OK |  |  |
| 86 | 59 min |  | 2026-12-13 21:01, without VAD, kaggle-t4 | 4.5 min | 6891 | 117 | 0.92 | OK |  |  |
| 87 | 63 min |  | 2026-12-13 22:52, without VAD | 0.8 min | 6387 | 102 | 0.90 | OK |  |  |
| 88 | 58 min |  | 2026-12-13 16:00, without VAD, runpod-3090 | 3.1 min | 5702 | 98 | 0.92 | OK |  |  |
| 89 | 76 min |  | 2026-12-13 22:53, without VAD | 0.2 min | 8290 | 110 | 0.91 | OK |  |  |
| 90 | 76 min |  | not recorded | not recorded | 8490 | 111 | 0.89 | OK |  |  |
| 91 | 61 min |  | 2026-12-13 22:53, without VAD | 0.2 min | 6726 | 111 | 0.90 | OK |  |  |
| 92 | 89 min |  | 2026-12-13 22:54, without VAD | 0.2 min | 9703 | 109 | 0.91 | OK |  |  |
| 93 | 70 min |  | 2026-12-13 22:54, without VAD | 0.2 min | 8296 | 118 | 0.91 | OK |  |  |
| 94 | 62 min |  | 2026-12-13 16:16, without VAD, runpod-3090 | 4.5 min | 6616 | 107 | 0.91 | OK |  |  |
| 95 | 70 min |  | 2026-12-13 16:27, without VAD, runpod-3090 | 6.3 min | 7998 | 115 | 0.92 | OK |  |  |
| 96 | 69 min |  | 2026-12-13 16:21, without VAD, runpod-3090 | 5.1 min | 7665 | 111 | 0.92 | OK |  |  |
| 97 | 58 min |  | 2026-12-13 22:55, without VAD | 0.2 min | 6806 | 118 | 0.91 | OK |  |  |
| 98 | 37 min |  | 2026-12-13 16:23, without VAD, runpod-3090 | 2.6 min | 3996 | 108 | 0.91 | OK |  |  |
| 99 | 61 min |  | 2026-12-13 16:36, without VAD, runpod-3090 | 4.4 min | 6133 | 101 | 0.93 | OK |  |  |
| 100 | 96 min |  | 2026-12-13 16:30, without VAD, runpod-3090 | 6.2 min | 9940 | 103 | 0.93 | OK |  |  |
| 101 | 64 min |  | 2026-12-13 22:55, without VAD | 0.2 min | 7023 | 110 | 0.93 | OK |  |  |
| 102 | 60 min |  | 2026-12-13 16:34, without VAD, runpod-3090 | 3.9 min | 6476 | 107 | 0.91 | OK |  |  |
| 103 | 82 min |  | not recorded | not recorded | 8207 | 100 | 0.92 | OK |  |  |
| 104 | 105 min |  | 2026-12-13 16:41, without VAD, runpod-3090 | 7.6 min | 11269 | 107 | 0.92 | OK |  |  |
| 105 | 99 min |  | 2026-12-13 16:55, without VAD, runpod-3090 | 7.9 min | 10879 | 110 | 0.91 | OK |  |  |
| 106 | 96 min |  | 2026-12-13 16:49, without VAD, runpod-3090 | 7.6 min | 11233 | 116 | 0.93 | OK |  |  |
| 107 | 54 min |  | not recorded | not recorded | 6662 | 123 | 0.93 | OK |  |  |
| 108 | 75 min |  | 2026-12-13 22:58, without VAD | 0.9 min | 7653 | 102 | 0.92 | OK |  |  |
| 109 | 26 min |  | 2026-12-13 17:02, without VAD, runpod-3090 | 2.3 min | 2667 | 102 | 0.92 | OK |  |  |
| 110 | 52 min |  | 2026-12-13 22:58, without VAD | 0.4 min | 5489 | 105 | 0.91 | OK |  |  |
| 111 | 74 min |  | 2026-12-13 22:59, without VAD | 0.6 min | 7540 | 102 | 0.92 | OK |  |  |
| 112 | 60 min |  | not recorded | not recorded | 6093 | 102 | 0.92 | OK |  |  |
| 113 | 110 min |  | 2026-12-13 23:02, without VAD | 0.4 min | 11056 | 101 | 0.93 | OK |  |  |
| 114 | 106 min |  | not recorded | not recorded | 11592 | 109 | 0.92 | OK |  |  |
| 115 | 94 min |  | 2026-12-13 17:22, without VAD, runpod-3090 | 7.0 min | 10133 | 108 | 0.93 | OK |  |  |
| 116 | 70 min |  | not recorded | not recorded | 7661 | 109 | 0.92 | OK |  |  |
| 117 | 95 min |  | not recorded | not recorded | 10136 | 107 | 0.90 | OK |  |  |
| 118 | 76 min |  | 2026-12-13 17:25, without VAD, runpod-3090 | 4.7 min | 7968 | 104 | 0.91 | OK |  |  |
| 119 | 49 min |  | 2026-12-13 17:35, without VAD, runpod-3090 | 3.5 min | 4649 | 95 | 0.92 | OK |  |  |
| 120 | 72 min |  | 2026-12-13 23:04, without VAD | 0.2 min | 7776 | 109 | 0.92 | OK |  |  |
| 121 | 31 min |  | 2026-12-13 17:38, without VAD, runpod-3090 | 2.9 min | 3164 | 103 | 0.92 | OK |  |  |
| 122 | 33 min |  | 2026-12-13 17:33, without VAD, runpod-3090 | 2.4 min | 3542 | 106 | 0.92 | OK |  |  |
| 123 | 52 min |  | 2026-12-13 17:43, without VAD, runpod-3090 | 4.9 min | 5749 | 111 | 0.91 | OK |  |  |
| 124 | 25 min |  | 2026-12-13 23:05, without VAD | 0.2 min | 2725 | 109 | 0.92 | OK |  |  |
| 125 | 22 min |  | 2026-12-13 17:44, without VAD, runpod-3090 | 1.9 min | 2252 | 102 | 0.94 | OK |  |  |
| 126 | 50 min |  | 2026-12-13 17:39, without VAD, runpod-3090 | 3.9 min | 5639 | 113 | 0.92 | OK |  |  |
| 127 | 53 min |  | 2026-12-13 17:49, without VAD, runpod-3090 | 4.3 min | 5858 | 110 | 0.92 | OK |  |  |
| 128 | 97 min |  | 2026-12-13 23:05, without VAD | 0.3 min | 9765 | 100 | 0.88 | OK |  |  |
| 129 | 21 min |  | 2026-12-13 17:50, without VAD, runpod-3090 | 1.6 min | 2108 | 100 | 0.91 | OK |  |  |
| 130 | 39 min |  | 2026-12-13 17:48, without VAD, runpod-3090 | 3.0 min | 4071 | 105 | 0.90 | OK |  |  |
| 131 | 117 min |  | 2026-12-13 17:58, without VAD, runpod-3090 | 7.9 min | 11781 | 101 | 0.91 | OK |  |  |
| 132 | 35 min |  | 2026-12-13 17:50, without VAD, runpod-3090 | 2.7 min | 4164 | 118 | 0.93 | OK |  |  |
| 133 | 37 min |  | 2026-12-13 18:01, without VAD, runpod-3090 | 2.8 min | 4409 | 119 | 0.92 | OK |  |  |
| 134 | 111 min |  | 2026-12-13 17:59, without VAD, runpod-3090 | 8.2 min | 12257 | 110 | 0.92 | OK |  |  |
| 135 | 84 min |  | 2026-12-13 18:06, without VAD, runpod-3090 | 5.3 min | 9006 | 107 | 0.92 | OK |  |  |
| 136 | 77 min |  | not recorded | not recorded | 8301 | 108 | 0.91 | OK |  |  |
| 137 | 38 min |  | 2026-12-13 18:08, without VAD, runpod-3090 | 2.2 min | 4084 | 106 | 0.91 | OK |  |  |
| 138 | 25 min |  | 2026-12-13 18:06, without VAD, runpod-3090 | 2.0 min | 2747 | 111 | 0.92 | OK |  |  |
| 139 | 56 min |  | 2026-12-13 18:13, without VAD, runpod-3090 | 4.3 min | 5059 | 91 | 0.91 | OK |  |  |
| 140 | 68 min |  | not recorded | not recorded | 6876 | 101 | 0.92 | OK |  |  |
| 141 | 79 min |  | 2026-12-13 23:07, without VAD | 0.2 min | 8176 | 103 | 0.90 | OK |  |  |
| 142 | 49 min |  | 2026-12-13 18:14, without VAD, runpod-3090 | 2.6 min | 4897 | 99 | 0.92 | OK |  |  |
| 143 | 64 min |  | not recorded | not recorded | 6842 | 107 | 0.93 | OK |  |  |
| 144 | 4 min |  | 2026-12-13 18:14, without VAD, runpod-3090 | 0.3 min | 574 | 136 | 0.92 | OK |  |  |
| 145 | 41 min |  | 2026-12-13 18:29, without VAD, runpod-3090 | 3.1 min | 4406 | 108 | 0.91 | OK |  |  |
| 146 | 135 min |  | 2026-12-13 18:23, without VAD, runpod-3090 | 9.0 min | 14663 | 109 | 0.93 | OK |  |  |
| 147 | 81 min |  | 2026-12-13 18:35, without VAD, runpod-3090 | 5.3 min | 8199 | 101 | 0.91 | OK |  |  |
| 148 | 84 min |  | 2026-12-13 18:28, without VAD, runpod-3090 | 4.8 min | 7386 | 88 | 0.92 | OK |  |  |
| 149 | 54 min |  | 2026-12-13 18:38, without VAD, runpod-3090 | 3.5 min | 5192 | 96 | 0.92 | OK |  |  |
| 150 | 49 min |  | 2026-12-13 18:31, without VAD, runpod-3090 | 2.8 min | 4221 | 86 | 0.90 | OK |  |  |
| 151 | 56 min |  | 2026-12-13 18:42, without VAD, runpod-3090 | 3.8 min | 5001 | 89 | 0.90 | OK |  |  |
| 152 | 67 min |  | 2026-12-13 23:10, without VAD | 0.3 min | 6817 | 102 | 0.91 | OK |  |  |
| 153 | 89 min |  | 2026-12-13 18:50, without VAD, runpod-3090 | 8.1 min | 9204 | 104 | 0.92 | OK |  |  |
| 154 | 98 min |  | 2026-12-13 18:42, without VAD, runpod-3090 | 6.7 min | 10921 | 112 | 0.90 | OK |  |  |
| 155 | 84 min |  | 2026-12-13 23:11, without VAD | 0.2 min | 8095 | 97 | 0.89 | OK |  |  |
| 156 | 98 min |  | 2026-12-13 23:11, without VAD | 0.2 min | 9600 | 98 | 0.92 | OK |  |  |
| 157 | 54 min |  | 2026-12-13 18:57, without VAD, runpod-3090 | 2.6 min | 4836 | 90 | 0.91 | OK |  |  |
| 158 | 30 min |  | 2026-12-13 23:11, without VAD | 0.2 min | 3190 | 105 | 0.92 | OK |  |  |
| 159 | 97 min |  | 2026-12-13 23:12, without VAD | 0.5 min | 8440 | 87 | 0.92 | OK |  |  |
| 160 | 37 min |  | 2026-12-13 18:54, without VAD, runpod-3090 | 5.0 min | 3404 | 92 | 0.92 | OK |  |  |
| 161 | 55 min |  | 2026-12-13 19:06, without VAD, runpod-3090 | 3.5 min | 5579 | 102 | 0.93 | OK |  |  |
| 162 | 62 min |  | 2026-12-13 23:12, without VAD | 0.4 min | 5230 | 84 | 0.92 | OK |  |  |
| 163 | 35 min |  | 2026-12-13 23:12, without VAD | 0.1 min | 3571 | 101 | 0.90 | OK |  |  |
| 164 | 63 min |  | 2026-12-13 19:06, without VAD, runpod-3090 | 5.2 min | 6313 | 101 | 0.93 | OK |  |  |
| 165 | 38 min |  | 2026-12-13 19:13, without VAD, runpod-3090 | 4.4 min | 3692 | 98 | 0.89 | OK |  |  |
| 166 | 19 min |  | 2026-12-13 19:07, without VAD, runpod-3090 | 1.2 min | 1882 | 98 | 0.91 | OK |  |  |
| 167 | 47 min |  | 2026-12-13 19:17, without VAD, runpod-3090 | 3.8 min | 4660 | 98 | 0.91 | OK |  |  |
| 168 | 54 min |  | not recorded | not recorded | 4758 | 88 | 0.87 | OK |  |  |
| 169 | 48 min |  | 2026-12-13 23:13, without VAD | 0.3 min | 4281 | 89 | 0.87 | OK |  |  |
| 170 | 64 min |  | 2026-12-13 19:14, without VAD, runpod-3090 | 4.2 min | 6452 | 101 | 0.92 | OK |  |  |
| 171 | 90 min |  | 2026-12-13 19:26, without VAD, runpod-3090 | 5.2 min | 8671 | 97 | 0.91 | OK |  |  |
| 172 | 50 min |  | 2026-12-13 19:17, without VAD, runpod-3090 | 2.8 min | 4173 | 84 | 0.91 | OK |  |  |
| 173 | 54 min |  | 2026-12-13 19:29, without VAD, runpod-3090 | 2.5 min | 5743 | 107 | 0.91 | OK |  |  |
<!-- TABLE END -->
