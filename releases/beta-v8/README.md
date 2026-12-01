# Theme Hospital PT-BR Beta V8

A versão V8 disponibiliza o arquivo `SOUND-0_PTBR_V8.DAT` já compilado, com 142 clips em português brasileiro incorporados.
**Data de lançamento: 2026-12-01**

Esta compilação usa o `SOUND-0.DAT` original como base e reconstrói os blocos físicos de áudio, atualizando as posições e os comprimentos da tabela interna. Assim, os WAVs substituídos podem ter duração própria, sem precisar caber no tamanho antigo do respectivo bloco.

O teste controlado anterior, com um áudio propositalmente longo colocado no chamado de médico da Clínica Geral, foi reproduzido integralmente no CorsixTH. Isso confirma o princípio de duração variável naquele teste específico; não substitui a validação geral desta Preview 1.

## Download

-   **[Baixar SOUND-0_PTBR_V8.DAT](SOUND-0_PTBR_V8.DAT)**
-   [Abrir o arquivo no
    GitHub](https://github.com/crazyphantombr-lang/theme-hospital-ptbr-dub/blob/main/releases/beta-v8/SOUND-0_PTBR_V8.DAT)
-   [Download
    direto](https://raw.githubusercontent.com/crazyphantombr-lang/theme-hospital-ptbr-dub/main/releases/beta-v8/SOUND-0_PTBR_V8.DAT)

## Conteúdo

- 142 clips substituídos:
  - 102 com status `Aprovado para publicação`;
  - 40 com status `Publicado V7`.
- Clip 274 não substituído, por decisão expressa do projeto.
- Clips `Refazer` não substituídos.
- 234 blocos físicos originais preservados byte a byte.
- 376 blocos RIFF/WAVE identificados na estrutura reconstruída.
- Tabela com 747 entradas, incluindo a entrada sentinela.
- WAVs individuais incluídos no repositório em `audio/beta-v8-preview-1/`.

## Instalação

Consulte o [guia completo de instalação](../../docs/instalacao.md). 

## Amostras de áudio

As amostras demonstrativas desta versão ficam em
[`samples/v8/`](../../samples/v8/). São arquivos MP3 para audição e não devem ser usados no jogo.

## Limitações conhecidas

-   A dublagem é parcial: 142 clips de 376 blocos identificados.
-   A voz sintetizada é publicada como está nesta beta.
-   Ainda não há simulação de alto-falante/PA, chiado ou estática. Esses
    efeitos e o refinamento da interpretação ficam planejados para
    versões futuras.
-   O ambiente de referência é Windows 10 + CorsixTH v0.70.1 Windows
    x64; outras configurações ainda precisam ser verificadas.
- 	Clips anteriores que sofreram aceleração podem estar defeituosos nesta versão.	