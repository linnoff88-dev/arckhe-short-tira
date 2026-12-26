# Playbook: from an empty folder to a finished short

**🇧🇷 [Português](PLAYBOOK.md) · 🇺🇸 [English](PLAYBOOK.en.md) · 🇪🇸 [Español](PLAYBOOK.es.md)**

How to build Photo Strip Short from scratch and then attach a short to each new long video. The finished code is in [`tira.py`](tira.py).

## 1. The folders

```
short-tira/
├── tira.py            the whole program
├── requirements.txt   numpy, opencv, Pillow
├── fontes/Sora.ttf    the on-screen font
├── exemplo/
│   ├── short.json     the plan: photos, sentences, ending
│   ├── capa.jpg       cover of the long video
│   ├── fotos/
│   └── voz/           one file per sentence
└── testes/teste.py
```

## 2. The design decisions

| Decision | Measure | Why |
|---|---|---|
| Screen | 1080x1920, 30 frames per second | the short format |
| Fixed header | 236 px at the top | says the series and whose story it is, at any second |
| Photo | 1080x770, full width | a landscape photo shows up large, with no blur on the sides |
| Text | from line 1040 to 1562, left of column 944 | off the photo and away from YouTube's buttons and title |
| Scrolling | the whole screen, in 0.52 s | one photo at a time; the next one only comes in after the previous one is completely out |
| Ending | real cover, real length, title | people recognize the video when they get to the channel |

## 3. The building order

```mermaid
flowchart LR
  A[short.json] --> B[carrega: checks and calculates timings]
  B --> C[tela: photo, headline and sentence]
  C --> D[quadro: camera and scrolling]
  D --> E[--folha: check]
  E --> F[--render: video in parts]
  B --> G[som: voice, music and volume]
  G --> F
  F --> H[short.mp4]
```

1. **`carrega`**: reads the plan, checks the files and adds up the time of each stop. It halts with a clear message when something is missing.
2. **`arruma`**: looks for the largest headline that fits with the sentence below it. If it doesn't fit, that's an error, never cut-off text.
3. **`tela`**: draws one stop. The photo moves slowly, with 7% of slack.
4. **`quadro`**: the camera moves down one screen per stop, with a motion trail only while scrolling.
5. **`som`**: voice in the center, music turned down while someone is speaking, final volume close to −14 LUFS.
6. **`render`**: splits the frames into parts, draws them in parallel and joins them with ffmpeg.

## 4. The request for your AI to build it

```
Build a Python program, in a single file, that reads a short.json and generates a 1080x1920 vertical video at 30 frames per second. Use Pillow, NumPy, OpenCV and ffmpeg; no AI and no internet service.

Design rules: fixed 236 px header; 1080x770 photo across the full width; headline and spoken sentence below the photo, never on top of it, and nothing important to the right of column 944 or below line 1562. One photo at a time: when the sentence changes, the whole screen scrolls up in 0.52 s. The sentence is on screen from the start and lights up word by word. At the end, the cover of the long video in a player with the real length, "FULL VIDEO ON THE CHANNEL" and the title.

Make three commands: --folha (one image with the frames of each stop), --render (the MP4) and --alinha (optional, times the words with whisper). Text that doesn't fit must raise an error, never come out cut off. Write tests for: nothing from the next photo showing up in a stop, text off the photo, timings in order, error messages and the final MP4.
```

## 5. Checking

```bash
python3 testes/teste.py
python3 tira.py exemplo/short.json --folha
```

Before publishing, look at the sheet and answer:

- Does the headline make sense on its own, without the rest of the video?
- Is the photo of the person, place and year the sentence talks about? If not, does the caption say so?
- Under someone's name in the header, does any headline talk about another person? Put the right name in the caption.
- Do two stops in a row have different headlines?

## 6. A short for each new long video

This is how the Aventuras ARCKHÉ AI channel does it, with a service that runs on its own. The pieces:

1. **Source:** each long video keeps its text, the voice for each sentence, the photos and the cover in one folder.
2. **Assembly:** a script writes the `short.json` with the sentences from the beginning of the story.
3. **Review:** an AI that did not assemble the short compares the frames with the original text. If it fails, another call changes only the photo, caption or headline, and the review starts again, with a limit of 4 rounds.
4. **Time to go out:** the short only enters the publishing queue after the long video is online, because the voice says it is on the channel.
5. **Veto:** the video stays on a page for 24 hours before going out.

The kit includes the video assembly. The publishing queue and the automatic review belong to each channel and do not come with it.

To run it every day on Linux, with a script of your own that writes the plans and calls `tira.py`:

```ini
# ~/.config/systemd/user/meus-shorts.service
[Service]
Type=oneshot
ExecStart=%h/arckhe-short-tira/.venv/bin/python %h/meus-shorts/faz.py

# ~/.config/systemd/user/meus-shorts.timer
[Timer]
OnCalendar=*-*-* 07:00
Persistent=true
[Install]
WantedBy=timers.target
```

```bash
systemctl --user enable --now meus-shorts.timer
```
