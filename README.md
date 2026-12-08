# bitworks-training-data

Training data for the **BITworks AI Lab** desktop app. The installer downloads it while installing
(the user ticks which classes), checks each file's SHA-256 and unpacks it into
`C:\ProgramData\BITworks AI Lab\Training Data\Class N\`.

> **Where are the photos?** Not in this Code tab: they are the zip files of the
> [**latest release**](https://github.com/bitworks021/bitworks-training-data/releases/latest).
> Download a zip and open it to see the folders of photos.

| Class | What's inside |
|---|---|
| 3 | Test sentences (no photos): Mood Meter fair test, Feeling Finder, Speech Recognition test, Translator test |
| 4 | 49 AI Vision experiments: about 10,400 photos and a trained model for each |
| 5 | 90 practice pictures with no people (animals, buildings, fruit, landscapes, vehicles, flowers), and practice faces: the AT&T Database of Faces (40 people, 10 photos each) |
| 6 | Hand gestures: finger counting, rock-paper-scissors, hand signs, new signs, left vs right hand (900 photos) |
| 7 | Objects for Teach the AI: book/bottle/nothing, pen/eraser, rock-paper-scissors, recycling (550 photos) |
| 8 | Hand signs for the neural-network lessons: fist, open, peace (150 photos) |

Every zip has one folder per experiment: `experiment.json` (lessons, categories) and `data/<Category>/`.

## Files in release v2026.12

| File | Size |
|---|---|
| [class-3-training-part1.zip](https://github.com/bitworks021/bitworks-training-data/releases/download/v2026.12/class-3-training-part1.zip) | 9 KB |
| [class-4-training-part1.zip](https://github.com/bitworks021/bitworks-training-data/releases/download/v2026.12/class-4-training-part1.zip) | 411 MB |
| [class-4-training-part2.zip](https://github.com/bitworks021/bitworks-training-data/releases/download/v2026.12/class-4-training-part2.zip) | 423 MB |
| [class-4-training-part3.zip](https://github.com/bitworks021/bitworks-training-data/releases/download/v2026.12/class-4-training-part3.zip) | 412 MB |
| [class-4-training-part4.zip](https://github.com/bitworks021/bitworks-training-data/releases/download/v2026.12/class-4-training-part4.zip) | 390 MB |
| [class-4-training-part5.zip](https://github.com/bitworks021/bitworks-training-data/releases/download/v2026.12/class-4-training-part5.zip) | 386 MB |
| [class-4-training-part6.zip](https://github.com/bitworks021/bitworks-training-data/releases/download/v2026.12/class-4-training-part6.zip) | 222 MB |
| [class-5-training-part1.zip](https://github.com/bitworks021/bitworks-training-data/releases/download/v2026.12/class-5-training-part1.zip) | 6 MB |
| [class-6-training-part1.zip](https://github.com/bitworks021/bitworks-training-data/releases/download/v2026.12/class-6-training-part1.zip) | 19 MB |
| [class-7-training-part1.zip](https://github.com/bitworks021/bitworks-training-data/releases/download/v2026.12/class-7-training-part1.zip) | 20 MB |
| [class-8-training-part1.zip](https://github.com/bitworks021/bitworks-training-data/releases/download/v2026.12/class-8-training-part1.zip) | 3 MB |

[training-data.ini](https://github.com/bitworks021/bitworks-training-data/releases/download/v2026.12/training-data.ini) lists every file with its SHA-256; the installer reads the same list from the portal.

## Photos

Photos for Classes 4, 6-8 and the Class 5 practice pictures were collected by a web image search, so their copyright belongs to their owners;
they are shared for classroom learning. The Class 3 sentences were written for BITworks.
The Class 5 practice faces are the AT&T Database of Faces (formerly the ORL Database of Faces), taken 1992-94 at the Olivetti Research Laboratory, Cambridge. **Credit: AT&T Laboratories Cambridge** ([source](https://www.cl.cam.ac.uk/research/dtg/attarchive/facedatabase.html)).
