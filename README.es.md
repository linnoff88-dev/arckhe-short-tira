# Short en tira: tus fotos se convierten en un short que lleva al video largo

[![Short en tira: tus fotos se convierten en un short que lleva al video largo](capa/capa.png)](https://linnoff88-dev.github.io/arckhe-short-tira/guia/es/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## Qué es

Short en tira es un programa gratis que convierte tres o cuatro fotos y frases cortas en un video vertical de 15 a 25 segundos. Cada foto aparece sola, a todo lo ancho, con el texto debajo. Al final aparece la portada de tu video largo, con el título, y la frase que invita a ir al canal. Sirve para quien tiene videos largos y fotos guardadas y no logra armar un short para cada uno. Necesitas una computadora con Python y ffmpeg; las frases y la voz son tuyas.

## 📖 Guía de uso

Guía completa: **https://linnoff88-dev.github.io/arckhe-short-tira/guia/es/** · Construir desde cero: **[PLAYBOOK.es.md](PLAYBOOK.es.md)**

## Pídele a tu IA que lo arme contigo

Pega esto en Claude Code o en Codex que funcione en tu computadora:

```
Lee el repositorio https://github.com/linnoff88-dev/arckhe-short-tira (el README completo) y explícame en lenguaje simple qué hace y qué no hace. No instales nada antes de que yo diga que sí.

Con mi sí: descarga el repositorio en una carpeta mía, revisa si tengo Python 3.10 o más nuevo y ffmpeg, instala lo que falte mostrándome antes el comando, y ejecuta las pruebas.

Después arma mi primer short conmigo. Pregunta cuál es mi video largo y pide la portada, el título, la duración, las fotos y su texto o transcripción. Elige de tres a cinco frases del momento más fuerte de la historia, sin contar el final, y muéstramelas antes de armar. Usa solo hechos que estén en mi material. Si la foto no muestra el momento de la frase, dilo en el pie de foto.

Genera la hoja de cuadros y muéstramela. Haz el video solo después de que yo apruebe la hoja. No publiques nada.
```

## Cuánto cuesta

El programa es gratis, funciona en tu computadora y no usa IA ni ningún servicio de pago. Si le pides ayuda a Claude Code o a Codex, cuenta para el límite de la suscripción que ya tienes.

## Qué incluye el kit

Este kit sirve para hacer un short a partir del material que ya tienes. Para eso, recibes:

- **El programa (`tira.py`):** arma la hoja de cuadros y el video terminado, en 1080x1920.
- **El ejemplo (`exemplo/`):** un short completo, con fotos, voz y el plan para copiar. Las fotos son de un viaje de Nei Maldaner a Quebec, en 2008.
- **Las pruebas (`testes/`):** revisan el tamaño, la duración, el sonido y que el texto quede fuera de la foto.
- **El playbook (`PLAYBOOK.es.md`):** cómo construir el programa a partir de una carpeta vacía y conectar un short a cada video nuevo.
- **La fuente Sora (`fontes/`):** la letra que se usa en la pantalla, de uso libre.

---

## Instalación técnica

Necesita Python 3.10+, `ffmpeg` y `ffprobe`. Probado en Linux; el código no usa nada exclusivo de ese sistema, pero no se probó en Windows ni en macOS.

```bash
git clone https://github.com/linnoff88-dev/arckhe-short-tira
cd short-tira
python3 -m venv .venv && . .venv/bin/activate
pip install -r requirements.txt
python3 testes/teste.py
python3 tira.py exemplo/short.json --folha     # exemplo/folha.jpg
python3 tira.py exemplo/short.json --render    # exemplo/short.mp4 y exemplo/short-capa.jpg
```

`--saida <pasta>` cambia el lugar donde se guardan los archivos.

### El plan (`short.json`)

```json
{
  "serie": "Memorias de Aventura",
  "numero": "#323",
  "linha": "Quién · dónde, cuándo",
  "paradas": [
    {
      "foto": "fotos/1.jpg",
      "legenda": "lo que muestra la foto",
      "manchete": [["APARECIÓ", "branco"], ["UN FANTASMA", "amarelo"]],
      "fala": "La frase que dice la voz y que se ilumina en la pantalla.",
      "voz": "voz/1.wav"
    },
    {
      "foto": "fotos/2.jpg",
      "legenda": "lo que muestra la segunda foto",
      "manchete": [["SUBIÓ", "branco"], ["AL FUERTE", "amarelo"]],
      "fala": "La segunda frase. Hacen falta al menos dos escenas.",
      "voz": "voz/2.wav"
    }
  ],
  "fecho": {
    "capa": "capa.jpg",
    "duracao": "3:07",
    "titulo": "El título del video largo",
    "perfil": "@tucanal",
    "chamada": ["VIDEO COMPLETO", "EN EL CANAL"],
    "fala": "El video completo está en el canal.",
    "voz": "voz/fecho.wav"
  },
  "musica": "musica.mp3"
}
```

- De 2 a 8 paradas y como máximo 60 segundos. Lo ideal es de 3 a 5 paradas.
- `voz`, `musica`, `legenda`, `duracao` y `perfil` son opcionales. Sin `voz`, el tiempo se calcula según el largo de la frase. Sin voz y sin música, el video sale mudo.
- `foco` (de 0 a 1) elige la altura del recorte de la foto; `pausa` cambia el silencio después de la frase; `musica_inicio` indica en qué segundo empieza la música.
- `python3 tira.py short.json --alinha` mide en la voz el momento de cada palabra. Necesita el paquete `openai-whisper`, que funciona en tu computadora y descarga un modelo la primera vez. Sin esto, el tiempo se reparte según el largo de las palabras.

### Pruebas

`python3 testes/teste.py` ejecuta 9 casos: una foto a la vez, texto fuera de la foto, palabras en orden, tiempo sin voz, hoja, mensajes de error, protección de tus archivos y el MP4 del ejemplo.

## El proceso, de principio a fin

1. 🧠 Elegir el video largo y separar portada, título, duración y fotos.
2. 🧠 Escribir de 3 a 5 frases del momento más fuerte de la historia, sin contar el final.
3. 🧠 Grabar o generar la voz, un archivo por frase (opcional).
4. ⚙️ `python3 tira.py short.json --alinha` (opcional, con voz).
5. ⚙️ `python3 tira.py short.json --folha` y 🧠 revisar los cuadros.
6. ⚙️ `python3 tira.py short.json --render`.
7. 🧠 Publicar el short después de que el video largo esté en línea.

## Origen

El formato nació en la serie Memórias de Aventura, del canal [Aventuras ARCKHÉ AI](https://www.youtube.com/@aventurasinema), para darle un short a cada video largo nuevo.

## Licencia

Código bajo MIT. Fuente Sora bajo SIL Open Font License (`fontes/OFL.txt`). Las fotos y la voz del ejemplo son para probar el programa; no las uses en otro trabajo.
