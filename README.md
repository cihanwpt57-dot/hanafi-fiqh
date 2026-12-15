# Hanafitisches Fiqh – Transkripte

Hanafitisches Fiqh: automatisch erzeugte Transkripte (überwiegend Whisper large-v3) von Unterrichtsreihen.
Übernommen am 15.12.2026 aus einer Proton-Drive-Sammlung („YouTube Transcripts“).

| Reihe | Lehrer | Sprache | Lektionen | Hauptfassung | Playlist |
|---|---|---|---|---|---|
| Maraqi al-Falah Sharh Nur al-Idah (Intermediate Islamic Law: Worship) | Shaykh Faraz Rabbani | Englisch | 173 | `transcripts/Maraqi al-Falah/Shaykh Faraz Rabbani/Whisper/` | https://www.youtube.com/playlist?list=PL4mTEQpP9b5HHV9CwMivt_9hTskffZ4dD |

## Aufbau

- `transcripts/<Werk>/<Lehrer>/<Fassung>/<NNN> - <Thema> [Video-ID].md` – eine Lektion pro Datei, jeder Absatz beginnt mit `[mm:ss]`.
- Fassungen: `Whisper` (Whisper large-v3), `Merged` (aus mehreren Quellen korrigiert; wo vorhanden die beste Fassung),
  `Jais-ASR`, `Gemini`, `Qwen` (Vergleichstranskripte), `Arqadhi` (redigierte Mitschriften von Freiwilligen).
- `overview.json` (Angaben zur Reihe, Themen je Lektion), `renames.json` (falls vorhanden: Original-YouTube-Titel mit
  Video-ID in `[…]`), `Processing Log.md`, `<Fassung>/Raw Data/` (Rohdaten).

## Hinweise zu den Reihen

### Maraqi al-Falah Sharh Nur al-Idah (Intermediate Islamic Law: Worship) – Shaykh Faraz Rabbani

English course (YouTube channel SeekersGuidance) by Shaykh Faraz Rabbani on al-Shurunbulali's Maraqi al-Falah, the Hanafi commentary on Nur al-Idah: purification, prayer, fasting, zakat and hajj. 173 videos, about 227 h.

- Hanafi fiqh: not a Shafi'i source. Do not cite it for Shafi'i rulings.
- Lesson numbers are playlist positions; the teacher's own session numbers (1a, 1b, 2a ...) are at the start of each topic.
- Whisper large-v3, without VAD and without hotwords, language auto (English with Arabic terms). Unreviewed machine output.
- Lessons 9 and 35-49 contain a class break in which Whisper wrote 'you' about every 30 s (silence, no speech lost).
- Topics are the video titles without the course name (2026-12-13).
