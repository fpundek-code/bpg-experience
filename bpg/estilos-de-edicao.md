# Estilos de edição BPG

Três modelos fixos. Todo vídeo sai em um deles. O `roteirista` indica o estilo no roteiro e o `editor-video` segue a ficha.

Base: análise de 17 referências da pasta do Drive `BPG · VÍDEOS PRONTOS` (fichas, padrões e o que não copiar em `bpg/referencias-edicao.md`). Frame de cada estilo em `bpg/assets/ref-estilo-1.jpg`, `ref-estilo-2.jpg` e `ref-estilo-3.jpg` (540x960). Logo provisório em `bpg/assets/logo-bpg-branco.png` (extraído do LOFI 01).

O que mudou em relação à versão anterior:
- **LOFI** foi confirmado por três vídeos (LOFI 01, 03, 04) e ganhou medidas.
- **IMPACTO** deixou de ser um estilo isolado. As sílabas empilhadas aparecem nas referências sempre dentro de um formato maior (tela dividida + serif itálica + b-roll), que aqui virou o estilo **EDITORIAL**.
- **DADO** se juntou aos CRIATIVOS do Juliano: as referências mostram número na tela com cartela de vidro e fala direta para a câmera. Virou o estilo **OFERTA / DADO**.

Medidas em % valem para quadro 1080x1920 (9:16). Posição vertical é o centro do elemento, contada do topo. Tamanho de fonte em % da altura do quadro (1% = 19 px).

## Regras comuns aos três estilos

| Item | Padrão |
|---|---|
| Formato | 1080x1920, 24 fps (drone pode ficar em 29,97 se a timeline toda for 29,97). Gravar em 4K e exportar em 1080x1920 |
| Legenda base | Poppins (Google Fonts), branca `#FFFFFF`, minúscula com pontuação normal, 1 a 3 palavras por vez, sem caixa, troca seca de palavra (sem pop, sem bounce). Sombra suave recomendada: preta, 40% de opacidade, desfoque ~8 px, deslocamento 0 (as referências não têm, mas sem ela a legenda some em fundo claro) |
| Ênfase | Palavra-chave em serif itálica de alto contraste (provável Playfair Display Italic; fonte exata não determinada). Nunca cor de destaque, nunca sublinhado |
| Áudio | Voz em -14 LUFS integrado, pico -1 dBTP. Trilha contínua 12 a 15 dB abaixo da voz (as referências ficam com piso entre -30 e -35 dB). Nenhum silêncio absoluto |
| Fim com logo reveal | Arquivo `LOGO REVEAL BPG (mov)`: 3840x2160 ProRes 422, 5 s, sem alfa, sem áudio. Para vertical: `scale=-2:2200,crop=1080:1920` (logo com brilho fica com ~50% da largura, centro em ~45% da altura). Duração usada nas referências: ~4 s, com som de impacto no início do glitch |
| B-roll | Só Porto Belo, região ou o próprio empreendimento (drone, obra, render oficial). Nada de banco de imagem estrangeiro |
| Texto na tela | Revisado antes de exportar. Número sempre com fonte e data; conta própria com "simulação ilustrativa"; preço com "valores aproximados" |

## Estilo 1: LOFI (entrevista cinematográfica)

Melhor referência: **`LOFI 01 - FELIPE.mp4`** (cor e legenda). Para hook falado, `LOFI 04 - FELIPE` ("investidor que é investidor de verdade não espera a eleição"). Frame: `bpg/assets/ref-estilo-1.jpg`.

| Elemento | Ficha técnica |
|---|---|
| Captação | Felipe sentado (ou em pé num corredor), olhar para fora da câmera como em entrevista, plano médio da cintura para cima, fundo real com profundidade (janela, vidro, corredor iluminado). Lapela |
| Ritmo | Quase sem corte duro (0,05 a 0,12 cortes/s medidos). Os cortes de fala são escondidos com troca de enquadramento: plano A (100%) e plano B (punch-in de 115% a 120%) alternando a cada 3 a 5 s |
| Legenda | Poppins SemiBold, ~2,5% da altura (~48 px), centro em **58% da altura**, centralizada horizontalmente. 1 a 3 palavras |
| Hook (ajuste BPG) | As referências LOFI começam no meio da frase, sem título. Daqui em diante: frase-título nos primeiros 2 s, em serif itálica ~5% da altura, centro em ~30% da altura, saindo quando a legenda começar |
| Logo | Logo BPG branco fixo o vídeo inteiro, ~13% da largura, centro em **84% da altura**, opacidade ~90% |
| Cor | Creme quente e desbotado, cara de filme. Medido: pretos em ~14 a 16 (de 255), brancos em ~240, saturação média ~22%. Fundo claro fica creme (≈ `#EDE6D0`) |
| Grade (ffmpeg, ponto de partida) | `eq=contrast=0.90:saturation=0.70:gamma=1.03,curves=r='0/0.07 1/0.97':g='0/0.06 1/0.95':b='0/0.05 1/0.90',colorbalance=rs=0.03:bs=-0.03:rh=0.03:bh=-0.05` (aproximado; conferir com `ref-estilo-1.jpg`) |
| Trilha | Instrumental calma (lo-fi, piano) baixa, ~-30 dB sob a voz |
| Final | Corta seco na última frase (padrão das três referências). Logo reveal opcional de 2 s |
| Duração | 18 a 30 s |
| Serve para | Opinião, bastidores, autoridade, análise de mercado falada, vida em Porto Belo. É o padrão para a maioria dos roteiros |

## Estilo 2: EDITORIAL (tela dividida + serif)

Melhor referência: **`ROTEIRO 05 - DRENAGEM.mp4`** (b-roll local, cartela de dado, logo reveal). Para sílabas empilhadas: `ROTEIRO 04 - quem vai comprar`. Para ritmo rápido de b-roll: `ROTEIRO 01 - PORTO BELO - V2 L222`. Linguagem de frase-chave com fundo desfocado: REELS da MI LOYOLA (outra marca, só como referência). Frame: `bpg/assets/ref-estilo-2.jpg`.

| Elemento | Ficha técnica |
|---|---|
| Captação | Felipe sentado, olhar fora da câmera, fundo escuro com uma faixa de luz quente atrás (luz prática ou refletor com gobo). Plano médio. Mais b-roll de drone e obra |
| Estrutura do quadro | Alterna dois layouts: (a) fala em tela cheia; (b) **tela dividida 50/50**: b-roll de 0% a 50% da altura (recorte 1080x960), Felipe de 50% a 100% (recorte centrado no rosto, cabeça em ~65% da altura) |
| Ritmo | 0,5 corte/s (ROTEIRO 04 e 05) até 1,4 corte/s (ROTEIRO 01). Padrão BPG: ~0,6 corte/s; b-roll troca a cada 1,5 a 2,5 s, sempre no ritmo da fala |
| Hook | Drone de Porto Belo nos 2 primeiros segundos com título em duas linhas: linha 1 em serif itálica (~5% da altura), linha 2 em Poppins Medium (~3,5%), centro em ~33% da altura ("Tem uma pergunta / sobre Porto Belo", "Drenagem / Alto Perequê") |
| Legenda | Poppins Medium, **3% da altura** (~58 px; as referências usam ~1,8%, pequeno demais), centro em **50% da altura** na tela dividida (logo acima da divisão) e em 58% na tela cheia |
| Palavra-chave | Serif itálica ~5 a 6% da altura, centro em ~55%, com 1 a 2 palavras em Poppins menor por baixo. Pode vir com desfoque do fundo (gblur ~20) por 1 a 2 s |
| Sílabas empilhadas (antigo IMPACTO) | 1 a 2 vezes por vídeo, só no hook ou na virada. Poppins Bold em caixa alta, cada linha ~7% da altura, alinhado à esquerda em x = 10%, bloco entre 10% e 35% da altura, branco com brilho suave (glow branco 30%). Ex.: IN / VES / TI / DOR |
| Cartela de dado | Cartela de vidro centrada, 70% da largura, cantos ~24 px, preenchimento branco 8 a 10% + desfoque do fundo, borda 2 px branca a 25%. Valor em serif itálica ~4,5%, rótulo em Poppins Medium caixa alta ~1,5% com espaçamento largo ("R$ 318 mil / INVESTIMENTO PREVISTO") |
| Logo | Sem logo fixo (as referências deixam a marca para o fim) |
| Cor | Âmbar quente e saturado, pretos marrons. Fundo ≈ `#553622`, faixa de luz ≈ `#D9A21A` a `#AB6915`. Medido: saturação média ~40 a 48%, pretos em ~15 |
| Grade (ffmpeg, ponto de partida) | `eq=contrast=1.05:saturation=1.10,colorbalance=rs=0.04:bs=-0.06:rm=0.05:bm=-0.05,curves=all='0/0.03 0.5/0.5 1/0.96'` no plano do Felipe. B-roll de drone só com `eq=saturation=1.05` para não brigar com o set |
| Trilha | Instrumental com pulso (cinematográfica leve), ~-28 dB sob a voz; impacto sonoro no logo reveal |
| Final | CTA falado curto + logo reveal glitch BPG (~4 s) |
| Duração | 35 a 50 s |
| Serve para | Análise de empreendimento, infraestrutura e obras da cidade, "erros do comprador", "o que ninguém te conta" |

## Estilo 3: OFERTA / DADO (número na tela)

Melhor referência: **`CRIATIVO 02 - JULIANO.mp4`** (cartela de vidro com entrada e parcelas). Variação de número com brilho: `CRIATIVO 03 - JULIANO`. Variação só drone com números 3D: `REELS PORTO BELO FINALIZADO FELIPE PUNDEK_OK` (usar a ideia, não o acabamento). Frame: `bpg/assets/ref-estilo-3.jpg`.

| Elemento | Ficha técnica |
|---|---|
| Captação | Felipe falando **direto para a câmera**, em pé ao lado de quadro branco com os números e depois sentado à mesa. Gestos para a câmera no CTA |
| Hook | Número na tela antes de 1 s, junto com a primeira frase ("Por apenas" + "ENTRADA R$ ..."). Nunca abrir sem número |
| Número, versão cartela | Corte para fundo azul-marinho em degradê (≈ `#0F334E` em cima a `#09111B` embaixo, com brilho suave) e cartelas de vidro entrando de lado com leve inclinação que se endireita. Cartela ~60% da largura, centro em ~33% (primeira) e ~50% (segunda). Rótulo Poppins Medium caixa alta ~1,3% com espaçamento largo; valor Poppins Bold ~5,5%. 2 a 3 s no total |
| Número, versão brilho | Número em Poppins Bold ~6% da altura sobre o próprio Felipe, centro em ~45%, com glow branco; palavra de apoio em serif itálica logo abaixo ("$11.000 / entrada", "Parcelas / $600") |
| Variação drone (série do m²) | Planos de drone de 3 a 5 s, número grande em fonte condensada bold caixa alta (Bebas Neue ou Anton provável) preso ao cenário, rótulo pequeno espaçado em cima. Número sempre inteiro dentro do quadro e com fonte + data |
| Legenda | Igual ao LOFI: Poppins SemiBold ~2,5%, centro em 58% |
| Logo | Logo BPG branco fixo, ~13% da largura, centro em 84% (como no CRIATIVO 02) |
| Ritmo | 0,25 a 0,3 corte/s + punch-in; troca de cenário (quadro branco para mesa) na metade |
| Cor | Escura e quente, low-key: média ≈ `#4C3B3B`, brancos em ~170 a 180 (sem estourar), saturação ~30%. Luz fria de recorte por trás |
| Grade (ffmpeg, ponto de partida) | `eq=contrast=1.08:brightness=-0.04:saturation=0.90,curves=all='0/0 0.6/0.55 1/0.80',colorbalance=bs=0.03:rh=0.03` |
| Trilha | Instrumental mais presente que no LOFI, subindo no CTA |
| Final | CTA falado e escrito ("Clique abaixo e fala comigo" / "Me chama no WhatsApp") + logo reveal glitch BPG (~4 s) |
| Duração | 20 a 30 s (drone: até 45 s; acima disso dividir em dois vídeos) |
| Compliance | Moeda única por vídeo (R$ para o público brasileiro), "valores aproximados", data da tabela, fonte de todo dado de mercado |
| Serve para | Anúncio de unidade e condição de pagamento, mercado em números, série do m², juros, temporada |

## Regra de escolha

| Pauta | Estilo |
|---|---|
| Mercado em números / série do m² | 3 (OFERTA / DADO) |
| Oferta de unidade, condição de pagamento | 3 (OFERTA / DADO) |
| Erros do comprador, "o que ninguém te conta" | 2 (EDITORIAL), com sílabas empilhadas no hook |
| Análise de empreendimento | 2 (EDITORIAL) |
| Infraestrutura e obras da cidade | 2 (EDITORIAL) |
| Opinião e análise falada | 1 (LOFI) |
| Vida em Porto Belo | 1 (LOFI) |
| Bastidores e prova | 1 (LOFI) |

Fora dos estilos fixos: institucional/tour do escritório (ver `INSTITUCIONAL BPG - INGLÊS - ESPAÇOS` em `referencias-edicao.md`).

## Pendências

- Arquivo original do logo (PNG ou SVG) para substituir o provisório
- Confirmar com o editor as fontes exatas: Poppins (legenda) parece certa; a serif itálica (provável Playfair Display Italic) e a condensada do drone (provável Bebas Neue ou Anton) não foram confirmadas
- Os parâmetros de grade são pontos de partida medidos em frames já tratados; validar num take bruto antes de virar preset
- Definir se a marca dourada "Felipe Pundek" (vídeo de drone) continua existindo ou se tudo assina como Grupo BPG
- Cartela de vidro, sílabas empilhadas e números 3D exigem motion (HyperFrames); legenda, punch-in e grade saem direto na edição
