# Short em tira: suas fotos viram um short que leva ao vídeo longo

[![Short em tira: suas fotos viram um short que leva ao vídeo longo](capa/capa.png)](https://linnoff88-dev.github.io/arckhe-short-tira/guia/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## O que é

O Short em tira é um programa grátis que transforma três ou quatro fotos e frases curtas num vídeo vertical de 15 a 25 segundos. Cada foto aparece sozinha, na largura toda, com o texto embaixo dela. No fim entra a capa do seu vídeo longo, com o título, e a frase que chama para o canal. Serve para quem tem vídeos longos e fotos guardadas e não consegue montar um short para cada um. Precisa de um computador com Python e ffmpeg; as frases e a voz são suas.

## 📖 Guia de uso

Guia completo: **https://linnoff88-dev.github.io/arckhe-short-tira/guia/** · Construir do zero: **[PLAYBOOK.md](PLAYBOOK.md)**

## Peça para a sua IA montar com você

Cole no Claude Code ou no Codex que roda no seu computador:

```
Leia o repositório https://github.com/linnoff88-dev/arckhe-short-tira (o README inteiro) e me explique em linguagem simples o que ele faz e o que ele não faz. Não instale nada antes do meu sim.

Com o meu sim: baixe o repositório numa pasta minha, veja se tenho Python 3.10 ou mais novo e ffmpeg, instale o que faltar me mostrando o comando antes, e rode os testes.

Depois monte o meu primeiro short comigo. Pergunte qual é o meu vídeo longo e peça a capa, o título, a duração, as fotos e o texto ou a transcrição dele. Escolha de três a cinco frases do momento mais forte da história, sem contar o final, e mostre para mim antes de montar. Use só fatos que estão no meu material. Se a foto não mostra o momento da frase, diga isso na legenda.

Gere a folha de quadros e me mostre. Só faça o vídeo depois que eu aprovar a folha. Não publique nada.
```

## Quanto custa

O programa é grátis, roda no seu computador e não chama IA nem serviço pago. Se você pedir ajuda ao Claude Code ou ao Codex, ele gasta a assinatura que você já tem.

## O que vem no kit

Este kit serve para fazer um short a partir do material que você já tem. Para isso, você recebe:

- **O programa (`tira.py`):** monta a folha de quadros e o vídeo pronto, em 1080x1920.
- **O exemplo (`exemplo/`):** um short completo, com fotos, voz e o plano para copiar. As fotos são de uma viagem do Nei Maldaner a Quebec, em 2008.
- **Os testes (`testes/`):** conferem o tamanho, a duração, o som e se o texto fica fora da foto.
- **O playbook (`PLAYBOOK.md`):** como construir o programa da pasta vazia e ligar um short a cada vídeo novo.
- **A fonte Sora (`fontes/`):** a letra usada na tela, livre para usar.

---

## Instalação técnica

Precisa de Python 3.10+, `ffmpeg` e `ffprobe`. Testado no Linux; o código não usa nada exclusivo dele, mas Windows e macOS não foram testados.

```bash
git clone https://github.com/linnoff88-dev/arckhe-short-tira
cd short-tira
python3 -m venv .venv && . .venv/bin/activate
pip install -r requirements.txt
python3 testes/teste.py
python3 tira.py exemplo/short.json --folha     # exemplo/folha.jpg
python3 tira.py exemplo/short.json --render    # exemplo/short.mp4 e exemplo/short-capa.jpg
```

`--saida <pasta>` muda onde os arquivos são gravados.

### O plano (`short.json`)

```json
{
  "serie": "Memórias de Aventura",
  "numero": "#323",
  "linha": "Quem · onde, quando",
  "paradas": [
    {
      "foto": "fotos/1.jpg",
      "legenda": "o que a foto mostra",
      "manchete": [["APARECEU", "branco"], ["UM FANTASMA", "amarelo"]],
      "fala": "A frase que a voz diz e que acende na tela.",
      "voz": "voz/1.wav"
    },
    {
      "foto": "fotos/2.jpg",
      "legenda": "o que a segunda foto mostra",
      "manchete": [["ELE SUBIU", "branco"], ["O FORTE", "amarelo"]],
      "fala": "A segunda frase. São pelo menos duas cenas.",
      "voz": "voz/2.wav"
    }
  ],
  "fecho": {
    "capa": "capa.jpg",
    "duracao": "3:07",
    "titulo": "O título do vídeo longo",
    "perfil": "@seucanal",
    "fala": "O vídeo completo está no canal.",
    "voz": "voz/fecho.wav"
  },
  "musica": "musica.mp3"
}
```

- De 2 a 8 paradas e no máximo 60 segundos. O bom é de 3 a 5 paradas.
- `voz`, `musica`, `legenda`, `duracao` e `perfil` são opcionais. Sem `voz`, o tempo sai do tamanho da frase. Sem voz e sem música, o vídeo sai mudo.
- `foco` (de 0 a 1) escolhe a altura do recorte da foto; `pausa` muda o silêncio depois da frase; `musica_inicio` diz de que segundo a música começa.
- `python3 tira.py short.json --alinha` mede na voz a hora de cada palavra. Precisa do pacote `openai-whisper`, que roda no seu computador e baixa um modelo na primeira vez. Sem isso, o tempo é dividido pelo tamanho das palavras.

### Testes

`python3 testes/teste.py` roda 9 casos: uma foto por vez, texto fora da foto, palavras em ordem, tempo sem voz, folha, mensagens de erro, proteção dos seus arquivos e o MP4 do exemplo.

## O processo, do início ao fim

1. 🧠 Escolher o vídeo longo e separar capa, título, duração e fotos.
2. 🧠 Escrever de 3 a 5 frases do momento mais forte da história, sem contar o final.
3. 🧠 Gravar ou gerar a voz, um arquivo por frase (opcional).
4. ⚙️ `python3 tira.py short.json --alinha` (opcional, com voz).
5. ⚙️ `python3 tira.py short.json --folha` e 🧠 conferir os quadros.
6. ⚙️ `python3 tira.py short.json --render`.
7. 🧠 Publicar o short depois que o vídeo longo estiver no ar.

## Origem

O formato nasceu na série Memórias de Aventura, do canal [Aventuras ARCKHÉ AI](https://www.youtube.com/@aventurasinema), para dar um short a cada vídeo longo novo.

## Licença

Código em MIT. Fonte Sora em SIL Open Font License (`fontes/OFL.txt`). As fotos e a voz do exemplo são para testar o programa; não use em outro trabalho.
