# Muse + Edição + Transições Cinetic v3

Kit para **gerar vídeos no Muse (Meta AI, meta.ai)**, **editar** e **colar os clipes com transições no estilo Cinetic v3**. Ele serve para duas coisas:

1. **Ensinar o Muse** a planejar e editar como o Claude faz: o arquivo [`GUIA-PARA-O-MUSE.md`](GUIA-PARA-O-MUSE.md) é escrito para a IA ler e seguir.
2. **Automatizar no computador**: skills do Claude Code e scripts que geram no Muse e montam o vídeo final.

## O que tem aqui

| Pasta / arquivo | O que é |
|---|---|
| [`GUIA-PARA-O-MUSE.md`](GUIA-PARA-O-MUSE.md) | Instruções para a IA: perguntas iniciais, tabela de planos, como escrever prompts que colam bem, controle de qualidade, quando usar cada transição, legendas, áudio e checklist. |
| [`skills/muse-edicao-cinetic/`](skills/muse-edicao-cinetic/) | **Skill principal**, chamada `muse-edicao-cinetic`: junta geração no Muse, edição e colagem com transições. |
| `skills/muse-edicao-cinetic/scripts/montar_muse.py` | Cola os clipes com transições Cinetic (coarse, split, bands, mix ou corte seco), cruza o áudio, põe música e normaliza o volume. |
| `skills/muse-edicao-cinetic/muse/*.mjs` | Scripts que abrem o meta.ai no Chrome logado, mandam o prompt e baixam o vídeo ou a imagem. |
| [`skills/editor-de-video/`](skills/editor-de-video/) | Skill de edição: proxy leve, cortes de silêncio, legenda palavra por palavra e render final. |
| [`skills/cinetic-studio/`](skills/cinetic-studio/) | Skill **Cinetic v3** original (licença MIT, autor leonxlnx/cinetic) com o motor de transições `fx.py`. |

## Como usar com o Muse (meta.ai)

1. Abra o meta.ai e mande o guia para o Muse. Duas formas:
   - cole o conteúdo de `GUIA-PARA-O-MUSE.md` na conversa, ou
   - se o repositório estiver público, mande o link do arquivo e peça: *"Leia este guia e siga-o para todos os vídeos desta conversa."*
2. Peça o vídeo, por exemplo: *"Faz um vídeo vertical de 30 s sobre [tema], tom [épico], com transições Cinetic."*
3. O Muse vai fazer as perguntas iniciais, mostrar a tabela de planos e gerar os clipes um por um.
4. Confira cada clipe e escolha os bons.
5. Para colar com as transições:
   - se o Muse puder rodar código, ele usa o `montar_muse.py`;
   - se não puder, ele entrega a **lista de montagem** (ordem, trecho de cada clipe, transição e duração) e você roda o script no PC (passo abaixo) ou pede ao Claude.

## Como usar no PC (Claude Code)

### Instalar

```powershell
git clone https://github.com/Barko019/muse-edicao-cinetic.git
cd muse-edicao-cinetic
Copy-Item -Recurse -Force skills\* $env:USERPROFILE\.claude\skills\
pip install opencv-python numpy
```

Também precisa de **FFmpeg** no PATH. Para gerar direto no Muse pelo terminal: **Node.js**, `npm i -g @lechcher/gflow-cli` e o Chrome logado no meta.ai.

### Pedir ao Claude

Basta falar: *"Usa a skill muse-edicao-cinetic: gera 4 clipes no Muse sobre [tema] e cola com transições."*

### Rodar os scripts direto

Gerar um clipe no Muse:

```powershell
$env:MODO="video"; node skills\muse-edicao-cinetic\muse\meta_gerar.mjs clipes c1 prompt1.txt
```

Montar o vídeo:

```powershell
# 1) prévia leve, para conferir
python skills\muse-edicao-cinetic\scripts\montar_muse.py previa.mp4 clipes\c1-01.mp4 clipes\c2-01.mp4 clipes\c3-01.mp4 --scale 0.5

# 2) versão final vertical 1080x1920 com música
python skills\muse-edicao-cinetic\scripts\montar_muse.py final.mp4 clipes\c1-01.mp4 clipes\c2-01.mp4 clipes\c3-01.mp4 --musica trilha.mp3
```

| Opção | Para que serve | Padrão |
|---|---|---|
| `--transicao` | `auto` (alterna coarse → split → bands), `coarse`, `split`, `bands`, `mix`, `corte` | `auto` |
| `--dur` | duração de cada transição, em segundos | `0.5` |
| `--w` / `--h` | tamanho final (`--w 1920 --h 1080` para horizontal) | `1080` × `1920` |
| `--fps` | quadros por segundo | `30` |
| `--scale` | `0.5` = prévia rápida | `1` |
| `--musica` / `--vol-musica` | trilha por baixo e o volume dela | sem música / `0.18` |
| `--corta` | aproveitar só um trecho: `"1:0.3-4.5,2:0-3"` (clipe 1 de 0,3 a 4,5 s; clipe 2 de 0 a 3 s; a contagem começa em 0) | clipe inteiro |

Depois de montar, legendas e narração saem com a skill `editor-de-video`.

## Créditos

- Cinetic v3 (`skills/cinetic-studio`): © leonxlnx, licença MIT (ver `skills/cinetic-studio/LICENSE.txt`).
- Geração pelo navegador: [@lechcher/gflow-cli](https://www.npmjs.com/package/@lechcher/gflow-cli).
