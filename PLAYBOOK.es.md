# Playbook: de la carpeta vacía al short listo

**🇧🇷 [Português](PLAYBOOK.md) · 🇺🇸 [English](PLAYBOOK.en.md) · 🇪🇸 [Español](PLAYBOOK.es.md)**

Cómo construir Short en tira desde cero y, después, conectar un short a cada video largo nuevo. El código listo está en [`tira.py`](tira.py).

## 1. Las carpetas

```
short-tira/
├── tira.py            el programa completo
├── requirements.txt   numpy, opencv, Pillow
├── fontes/Sora.ttf    la letra de la pantalla
├── exemplo/
│   ├── short.json     el plan: fotos, frases, cierre
│   ├── capa.jpg       portada del video largo
│   ├── fotos/
│   └── voz/           un archivo por frase
└── testes/teste.py
```

## 2. Las decisiones de diseño

| Decisión | Medida | Por qué |
|---|---|---|
| Pantalla | 1080x1920, 30 cuadros por segundo | formato del short |
| Encabezado fijo | 236 px arriba | dice la serie y de quién es la historia, en cualquier segundo |
| Foto | 1080x770, en todo el ancho | la foto horizontal se ve grande y sin zonas borrosas a los lados |
| Texto | de la línea 1040 a la 1562, a la izquierda de la columna 944 | fuera de la foto y lejos de los botones y del título de YouTube |
| Desplazamiento | la pantalla entera, en 0,52 s | una foto a la vez; la siguiente solo entra cuando la anterior ya salió por completo |
| Cierre | portada real, duración real, título | la persona reconoce el video cuando llega al canal |

## 3. El orden de construcción

```mermaid
flowchart LR
  A[short.json] --> B[carrega: revisa y calcula los tiempos]
  B --> C[tela: foto, titular y frase]
  C --> D[quadro: cámara y desplazamiento]
  D --> E[--folha: revisar]
  E --> F[--render: video en partes]
  B --> G[som: voz, música y volumen]
  G --> F
  F --> H[short.mp4]
```

1. **`carrega`**: lee el plan, revisa los archivos y suma el tiempo de cada parada. Se detiene con un mensaje claro cuando falta algo.
2. **`arruma`**: busca el titular más grande que cabe con la frase debajo. Si no cabe, es un error; el texto nunca se corta.
3. **`tela`**: dibuja una parada. La foto se mueve despacio, con un 7% de margen.
4. **`quadro`**: la cámara baja una pantalla por parada, con estela solo durante el desplazamiento.
5. **`som`**: voz al centro, música baja mientras alguien habla, volumen final cerca de −14 LUFS.
6. **`render`**: divide los cuadros en partes, los dibuja en paralelo y los une con ffmpeg.

## 4. El pedido para que tu IA lo construya

```
Construye un programa en Python, en un solo archivo, que lea un short.json y genere un video vertical de 1080x1920 a 30 cuadros por segundo. Usa Pillow, NumPy, OpenCV y ffmpeg; ninguna IA y ningún servicio de internet.

Reglas del diseño: encabezado fijo de 236 px; foto de 1080x770 en todo el ancho; titular y frase hablada debajo de la foto, nunca encima de ella, y nada importante a la derecha de la columna 944 ni por debajo de la línea 1562. Una foto a la vez: al cambiar de frase, la pantalla entera se desplaza hacia arriba en 0,52 s. La frase está en la pantalla desde el comienzo y se ilumina palabra por palabra. Al final, la portada del video largo en un reproductor con la duración real, "VIDEO COMPLETO EN EL CANAL" y el título.

Haz tres comandos: --folha (una imagen con los cuadros de cada parada), --render (el MP4) y --alinha (opcional, mide las palabras con whisper). El texto que no cabe tiene que dar error, nunca salir cortado. Escribe pruebas para: que nada de la siguiente foto aparezca en una parada, texto fuera de la foto, tiempos en orden, mensajes de error y el MP4 final.
```

## 5. Revisar

```bash
python3 testes/teste.py
python3 tira.py exemplo/short.json --folha
```

Antes de publicar, mira la hoja de cuadros y responde:

- ¿El titular se entiende solo, sin el resto del video?
- ¿La foto es de la persona, del lugar y del año que dice la frase? Si no lo es, ¿el pie de foto lo avisa?
- Bajo el nombre de alguien en el encabezado, ¿algún titular habla de otra persona? Pon el nombre correcto en el pie de foto.
- ¿Dos paradas seguidas tienen titulares diferentes?

## 6. Un short para cada video largo nuevo

Así lo hace el canal Aventuras ARCKHÉ AI, con un servicio que funciona solo. Las piezas:

1. **Fuente:** cada video largo guarda el texto, la voz por frase, las fotos y la portada en una carpeta.
2. **Montaje:** un script escribe el `short.json` con las frases del comienzo de la historia.
3. **Revisión:** una IA que no montó el short compara los cuadros con el texto original. Si no lo aprueba, otra llamada cambia solo foto, pie de foto o titular, y la revisión vuelve a empezar, con un límite de 4 vueltas.
4. **Hora de salir:** el short solo entra en la fila de publicación después de que el video largo está publicado, porque la voz dice que está en el canal.
5. **Veto:** el video queda en una página durante 24 horas antes de salir.

El kit trae el montaje del video. La fila de publicación y la revisión automática son de cada canal y no vienen incluidas.

Para ejecutarlo todos los días en Linux, con un script tuyo que escribe los planes y llama a `tira.py`:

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
