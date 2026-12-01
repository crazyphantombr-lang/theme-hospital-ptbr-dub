# Theme Hospital — Tradução e Dublagem PT-BR

![Projeto Theme Hospital PT-BR](assets/banner-theme-hospital-ptbr.jpg)

**Projeto independente de tradução e dublagem de Theme Hospital para português brasileiro.**

![Status](https://img.shields.io/badge/status-beta-orange)
![Idioma](https://img.shields.io/badge/idioma-Portugu%C3%AAs%20Brasileiro-green)
![Release](https://img.shields.io/badge/release-Beta%20V8%20Preview%201-blue)

## Sobre o projeto

O projeto busca adaptar os anúncios e falas de *Theme Hospital* para português brasileiro, preservando o humor, a personalidade e o ritmo do jogo.

O trabalho envolve identificação dos clips, transcrição, tradução, síntese de voz, processamento de áudio, auditoria dos gatilhos do jogo e reconstrução dos bancos de som.

Projeto independente, sem vínculo oficial com Bullfrog Productions, Electronic Arts ou CorsixTH.

## Versão mais recente preparada

### Beta V8 Preview 1 — Duração variável

<sup>Pré-lançamento para testes. Ainda não é uma publicação oficial.</sup>

A Preview 1 apresenta uma reconstrução do `SOUND-0.DAT` que permite que os blocos de áudio tenham tamanhos diferentes dos blocos originais. A tabela interna de posições e comprimentos é atualizada durante a reconstrução.

- **142 clips em português brasileiro** incorporados.
- 102 clips com status `Aprovado para publicação`.
- 40 clips preservados da publicação V7.
- Clip 274 excluído da substituição, conforme decisão do projeto.
- Clips com status `Refazer` não foram substituídos.
- Os outros sons originais foram preservados.
- Manifesto detalhado em `releases/beta-v8/manifesto-beta-v8-preview-1.csv`.

**Download do arquivo experimental:**

[`SOUND-0_PTBR_V8.DAT`](releases/beta-v8/SOUND-0_PTBR_V8.DAT)

Consulte as [notas do release](releases/beta-v8/README.md) e o [guia de instalação e teste](docs/instalacao.md).

> Atenção: o teste controlado com um bloco de duração ampliada foi reproduzido integralmente no jogo. A compilação geral de 142 clips ainda precisa de teste de reprodução no CorsixTH antes de ser promovida a release público.


## Conteúdo do repositório

- `docs/` — documentação, instalação e catálogo de falas.
- `releases/` — arquivos DAT e notas de cada versão.
- `audio/beta-v8-preview-1/` — WAVs individuais usados na Preview 1.
- `samples/` — amostras MP3 demonstrativas da dos releases.
- `assets/` — imagem de apresentação do projeto.
- `translations/` — índice de traduções.

## Formato de áudio das dublagens

Os WAVs dublados usados na deste projeto estão em PCM mono, 22.050 Hz, 8-bit unsigned. A duração de cada clip é armazenada de acordo com o WAV inserido; pode ou não ter sido aplicada aceleração durante a montagem do DAT (aceleração será descontinuada na próxima versão).

## Instalação

Consulte [`docs/instalacao.md`](docs/instalacao.md).

## Aviso legal

*Theme Hospital* e seus elementos são propriedade de seus respectivos titulares. Este é um projeto independente, feito por fãs, sem vínculo, patrocínio ou aprovação da Bullfrog Productions, Electronic Arts ou CorsixTH. O usuário deve possuir uma cópia legítima do jogo. Os direitos sobre o jogo e os arquivos originais permanecem com seus respectivos titulares.
