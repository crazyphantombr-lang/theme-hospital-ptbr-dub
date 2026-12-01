# Instalação da dublagem Theme Hospital PT-BR

## Pass-a-passo

1. Feche o Theme Hospital e o CorsixTH.
2. Localize a pasta de dados efetivamente usada pelo CorsixTH.
3. Faça uma cópia de segurança do `SOUND-0.DAT` original.
4. Copie `releases/beta-v8/SOUND-0_V8.DAT` para essa pasta.
5. Renomeie a cópia para `SOUND-0.DAT`.
6. Inicie o CorsixTH e teste os anúncios e as chamadas do jogo.

## Releases disponíveis

Até a publicação beta-v7 mantinhamos os blocos de audio em tamanho fixo original.

A partir da beta-v8 os blocos de audio tem tamanhos variáveis. Este será o novo padrão para publicações, substituindo a aceleração de audio, porém os audios antigos deverão ser refeitos. (O teste controlado de um clip longo funcionou, mas a compilação geral de 142 clips ainda precisa ser testada no jogo.)

### Restauração

Feche o jogo, remova `SOUND-0.DAT` experimental e restaure o backup original com o nome `SOUND-0.DAT`.


## Compatibilidade

O ambiente de referência documentado anteriormente é CorsixTH v0.70.1 Windows x64. Outras versões e configurações não foram verificadas nesta preparação.
