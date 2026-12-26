# Playbook: da pasta vazia ao short pronto

**🇧🇷 [Português](PLAYBOOK.md) · 🇺🇸 [English](PLAYBOOK.en.md) · 🇪🇸 [Español](PLAYBOOK.es.md)**

Como construir o Short em tira do zero e, depois, ligar um short a cada vídeo longo novo. O código pronto está em [`tira.py`](tira.py).

## 1. As pastas

```
short-tira/
├── tira.py            o programa inteiro
├── requirements.txt   numpy, opencv, Pillow
├── fontes/Sora.ttf    a letra da tela
├── exemplo/
│   ├── short.json     o plano: fotos, frases, fecho
│   ├── capa.jpg       capa do vídeo longo
│   ├── fotos/
│   └── voz/           um arquivo por frase
└── testes/teste.py
```

## 2. As decisões de desenho

| Decisão | Medida | Por quê |
|---|---|---|
| Tela | 1080x1920, 30 quadros por segundo | formato do short |
| Cabeçalho fixo | 236 px no alto | diz a série e de quem é a história, em qualquer segundo |
| Foto | 1080x770, na largura toda | foto deitada aparece grande e sem borrão dos lados |
| Texto | da linha 1040 até a 1562, à esquerda da coluna 944 | fora da foto e longe dos botões e do título do YouTube |
| Rolagem | a tela inteira, em 0,52 s | uma foto por vez; a próxima só entra depois que a anterior sai inteira |
| Fecho | capa real, duração real, título | a pessoa reconhece o vídeo quando chega ao canal |

## 3. A ordem de construção

```mermaid
flowchart LR
  A[short.json] --> B[carrega: confere e calcula os tempos]
  B --> C[tela: foto, manchete e frase]
  C --> D[quadro: câmera e rolagem]
  D --> E[--folha: conferir]
  E --> F[--render: vídeo em partes]
  B --> G[som: voz, música e volume]
  G --> F
  F --> H[short.mp4]
```

1. **`carrega`**: lê o plano, confere os arquivos e soma o tempo de cada parada. Para com uma mensagem clara quando falta algo.
2. **`arruma`**: procura a maior manchete que cabe com a frase embaixo dela. Não couber é erro, nunca texto cortado.
3. **`tela`**: desenha uma parada. A foto anda devagar, com 7% de folga.
4. **`quadro`**: a câmera desce uma tela por parada, com rastro só durante a rolagem.
5. **`som`**: voz no centro, música baixa enquanto alguém fala, volume final perto de −14 LUFS.
6. **`render`**: divide os quadros em partes, desenha em paralelo e junta com o ffmpeg.

## 4. O pedido para a sua IA construir

```
Construa um programa em Python, num arquivo só, que lê um short.json e gera um vídeo vertical de 1080x1920 a 30 quadros por segundo. Use Pillow, NumPy, OpenCV e ffmpeg; nenhuma IA e nenhum serviço de internet.

Regras do desenho: cabeçalho fixo de 236 px; foto de 1080x770 na largura toda; manchete e frase falada embaixo da foto, nunca em cima dela, e nada importante à direita da coluna 944 nem abaixo da linha 1562. Uma foto por vez: ao trocar de frase, a tela inteira rola para cima em 0,52 s. A frase está na tela desde o começo e acende palavra por palavra. No fim, a capa do vídeo longo num tocador com a duração real, "VÍDEO COMPLETO NO CANAL" e o título.

Faça três comandos: --folha (uma imagem com os quadros de cada parada), --render (o MP4) e --alinha (opcional, mede as palavras com o whisper). Texto que não cabe tem de dar erro, nunca sair cortado. Escreva testes para: nada da próxima foto aparecer numa parada, texto fora da foto, tempos em ordem, mensagens de erro e o MP4 final.
```

## 5. Conferir

```bash
python3 testes/teste.py
python3 tira.py exemplo/short.json --folha
```

Antes de publicar, olhe a folha e responda:

- A manchete se entende sozinha, sem o resto do vídeo?
- A foto é da pessoa, do lugar e do ano que a frase diz? Se não é, a legenda avisa?
- Sob o nome de alguém no cabeçalho, alguma manchete fala de outra pessoa? Ponha o nome certo na legenda.
- Duas paradas seguidas têm manchetes diferentes?

## 6. Um short para cada vídeo longo novo

É assim que o canal Aventuras ARCKHÉ AI faz, com um serviço que roda sozinho. As peças:

1. **Fonte:** cada vídeo longo guarda o texto, a voz por frase, as fotos e a capa numa pasta.
2. **Montagem:** um script escreve o `short.json` com as frases do começo da história.
3. **Revisão:** uma IA que não montou o short compara os quadros com o texto original. Reprovou, outra chamada troca só foto, legenda ou manchete, e a revisão recomeça, com limite de 4 voltas.
4. **Hora de sair:** o short só entra na fila de publicação depois que o vídeo longo está no ar, porque a voz diz que ele está no canal.
5. **Veto:** o vídeo fica numa página por 24 horas antes de sair.

O kit traz a montagem do vídeo. A fila de publicação e a revisão automática são de cada canal e não vêm junto.

Para rodar todo dia no Linux, com um script seu que escreve os planos e chama o `tira.py`:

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
