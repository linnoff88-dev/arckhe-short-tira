# Photo Strip Short: your photos become a short that leads to the long video

[![Photo Strip Short: your photos become a short that leads to the long video](capa/capa.png)](https://linnoff88-dev.github.io/arckhe-short-tira/guia/en/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## What it is

Photo Strip Short is a free program that turns three or four photos and short sentences into a vertical video of 15 to 25 seconds. Each photo appears on its own, at full width, with the text below it. At the end comes the cover of your long video, with its title, and the sentence that invites people to the channel. It is for people who have long videos and saved photos and can't manage to put together a short for each one. It needs a computer with Python and ffmpeg; the sentences and the voice are yours.

## 📖 User guide

Full guide: **https://linnoff88-dev.github.io/arckhe-short-tira/guia/en/** · Build it from scratch: **[PLAYBOOK.en.md](PLAYBOOK.en.md)**

## Ask your AI to set it up with you

Paste this into the Claude Code or Codex running on your computer:

```
Read the repository https://github.com/linnoff88-dev/arckhe-short-tira (the whole README) and explain to me in simple language what it does and what it does not do. Don't install anything before I say yes.

Once I say yes: download the repository into a folder of mine, check whether I have Python 3.10 or newer and ffmpeg, install whatever is missing, showing me the command first, and run the tests.

Then put together my first short with me. Ask which one is my long video and ask for its cover, title, length, photos and its text or transcript. Choose three to five sentences from the strongest moment of the story, without giving away the ending, and show them to me before building. Use only facts that are in my material. If the photo doesn't show the moment in the sentence, say so in the caption.

Generate the frame sheet and show it to me. Only make the video after I approve the sheet. Don't publish anything.
```

## How much it costs

The program is free, runs on your computer and does not call any AI or paid service. If you ask Claude Code or Codex for help, it uses the subscription you already have.

## What's in the kit

This kit is for making a short from the material you already have. For that, you get:

- **The program (`tira.py`):** builds the frame sheet and the finished video, in 1080x1920.
- **The example (`exemplo/`):** a complete short, with photos, voice and the plan for you to copy. The photos are from a trip Nei Maldaner took to Quebec, in 2008.
- **The tests (`testes/`):** check the size, the length, the sound and whether the text stays off the photo.
- **The playbook (`PLAYBOOK.en.md`):** how to build the program from an empty folder and attach a short to each new video.
- **The Sora font (`fontes/`):** the typeface used on screen, free to use.

---

## Technical installation

You need Python 3.10+, `ffmpeg` and `ffprobe`. Tested on Linux; the code uses nothing exclusive to it, but Windows and macOS have not been tested.

```bash
git clone https://github.com/linnoff88-dev/arckhe-short-tira
cd short-tira
python3 -m venv .venv && . .venv/bin/activate
pip install -r requirements.txt
python3 testes/teste.py
python3 tira.py exemplo/short.json --folha     # exemplo/folha.jpg
python3 tira.py exemplo/short.json --render    # exemplo/short.mp4 and exemplo/short-capa.jpg
```

`--saida <pasta>` changes where the files are saved.

### The plan (`short.json`)

```json
{
  "serie": "Adventure Memories",
  "numero": "#323",
  "linha": "Who · where, when",
  "paradas": [
    {
      "foto": "fotos/1.jpg",
      "legenda": "what the photo shows",
      "manchete": [["A GHOST", "branco"], ["APPEARED", "amarelo"]],
      "fala": "The sentence the voice says and that lights up on screen.",
      "voz": "voz/1.wav"
    },
    {
      "foto": "fotos/2.jpg",
      "legenda": "what the second photo shows",
      "manchete": [["HE CLIMBED", "branco"], ["THE FORT", "amarelo"]],
      "fala": "The second sentence. You need at least two scenes.",
      "voz": "voz/2.wav"
    }
  ],
  "fecho": {
    "capa": "capa.jpg",
    "duracao": "3:07",
    "titulo": "The title of the long video",
    "perfil": "@yourchannel",
    "chamada": ["FULL VIDEO", "ON THE CHANNEL"],
    "fala": "The full video is on the channel.",
    "voz": "voz/fecho.wav"
  },
  "musica": "musica.mp3"
}
```

- From 2 to 8 stops (`paradas`) and at most 60 seconds. The sweet spot is 3 to 5 stops.
- `voz`, `musica`, `legenda`, `duracao` and `perfil` are optional. Without `voz`, the timing comes from the length of the sentence. With no voice and no music, the video comes out silent.
- `foco` (from 0 to 1) chooses the height of the photo crop; `pausa` changes the silence after the sentence; `musica_inicio` says at which second the music starts.
- `python3 tira.py short.json --alinha` measures the timing of each word in the voice recording. It needs the `openai-whisper` package, which runs on your computer and downloads a model the first time. Without it, the time is divided according to the length of the words.

### Tests

`python3 testes/teste.py` runs 9 cases: one photo at a time, text off the photo, words in order, timing without voice, frame sheet, error messages, protection of your files and the example MP4.

## The process, from start to finish

1. 🧠 Choose the long video and set aside the cover, title, length and photos.
2. 🧠 Write 3 to 5 sentences from the strongest moment of the story, without giving away the ending.
3. 🧠 Record or generate the voice, one file per sentence (optional).
4. ⚙️ `python3 tira.py short.json --alinha` (optional, with voice).
5. ⚙️ `python3 tira.py short.json --folha` and 🧠 check the frames.
6. ⚙️ `python3 tira.py short.json --render`.
7. 🧠 Publish the short after the long video is live.

## Origin

The format was born in the Memórias de Aventura series, from the [Aventuras ARCKHÉ AI](https://www.youtube.com/@aventurasinema) channel, to give each new long video a short.

## License

Code under MIT. Sora font under the SIL Open Font License (`fontes/OFL.txt`). The example photos and voice are for testing the program; do not use them in other work.
