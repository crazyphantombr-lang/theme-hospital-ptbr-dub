# Theme Hospital PT-BR — Beta V8 Preview 1

**Nome de versão sugerido:** Beta V8 Preview 1 — Duração variável  
**Estado:** pré-lançamento experimental; não publicado oficialmente.

## Download

[`SOUND-0_PTBR_BETA_V8_PREVIEW_1.DAT`](SOUND-0_PTBR_BETA_V8_PREVIEW_1.DAT)

## O que esta versão testa

Esta compilação usa o `SOUND-0.DAT` original como base e reconstrói os blocos físicos de áudio, atualizando as posições e os comprimentos da tabela interna. Assim, os WAVs substituídos podem ter duração própria, sem precisar caber no tamanho antigo do respectivo bloco.

O teste controlado anterior, com um áudio propositalmente longo colocado no chamado de médico da Clínica Geral, foi reproduzido integralmente no CorsixTH. Isso confirma o princípio de duração variável naquele teste específico; não substitui a validação geral desta Preview 1.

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

## Formato e reconstrução

Os WAVs dublados inseridos estão em PCM mono, 22.050 Hz, 8-bit unsigned. A compilação não aplicou aceleração adicional: os arquivos WAV fornecidos no pacote de origem foram inseridos como estavam.

Os blocos de áudio foram alinhados a 16 bytes; os tamanhos e posições da tabela foram atualizados. Os blocos não substituídos foram preservados byte a byte.

## Verificações realizadas

- 142 WAVs de substituição encontrados e validados.
- Formato dos 142 WAVs: PCM mono, 22.050 Hz, 8-bit.
- Correspondência entre cada WAV e seu bloco interno verificada por comparação dos bytes.
- 234 blocos não substituídos comparados byte a byte com o backup original.
- 376 blocos físicos RIFF/WAVE percorridos sem lacunas na região de dados.
- Tabela e ponteiro final verificados.
- Clip 274 (`REQD009.WAV`) preservado do arquivo original.

**Não realizado:** teste completo de todos os 142 clips dentro do jogo. A validação estrutural não prova, sozinha, que todos os eventos e chamadas reproduzirão corretamente.

## Manifesto

O arquivo `manifesto-beta-v8-preview-1.csv` registra, por clip, o WAV original, metadado, tradução, status, nome do WAV dublado, duração, formato e informações de evento/gatilho disponíveis na planilha mestre.

## Instalação de teste

1. Feche o CorsixTH.
2. Faça uma cópia de segurança do `SOUND-0.DAT` original.
3. Copie este arquivo para a pasta de dados usada pelo CorsixTH.
4. Renomeie a cópia experimental para `SOUND-0.DAT`.
5. Inicie o jogo e teste chamadas de salas, anúncios e falas de funcionários.
6. Se houver falha, feche o jogo e restaure o backup.

Não substitua a V7 preservada no repositório. Esta Preview 1 é um arquivo experimental separado.

## Critério para promoção a release

A Beta V8 só deverá ser promovida depois que o usuário testar a compilação geral no jogo e autorizar explicitamente a publicação. Não houve publicação no GitHub nesta preparação.
