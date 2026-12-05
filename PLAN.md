# SANFONA: plano do firmware

O M-VAVE **SMK-37 Pro vira uma sanfona de forró**. As 37 teclas são a mão direita. Os 16 pads viram os **baixos**
da mão esquerda, num baixo Stradella compactado. Um fader vira o **fole**: a força e o jeito de abrir e fechar dão
a expressão, como numa sanfona de verdade. Um **trio pé-de-serra** acompanha: zabumba e triângulo tocando baião,
xote, xaxado e arrasta-pé, e a mão esquerda pode tocar sozinha no ritmo.

É uma firmware nova, feita para o SMK. Não é port de nenhuma das nossas do FM-1: ela só faz sentido com teclado,
pads e faders.

**Mood board:** [`docs/moodboard/index.html`](docs/moodboard/index.html). Abra no navegador e toque: tela do SMK
(240×240) com a sanfona respirando, teclado, baixos, fole, registros e o trio. Também mostra a paleta risográfica e
as regras de desenho.

Criado em 2026-12-05. Pasta: `projetos-git/sanfona-firmware` (repositório `saulofilho/sanfona-firmware`). Nada clonado ainda.

## Referências

- **O livro *Jamaican Record Labels Archive*** (iniciado por @saidandhisproject, design de @satucollective,
  publicado por @kamengski; reel enviado por você em 2026-12-05). É a referência visual, para aprender e não para
  copiar:
  - **Três tintas risográficas e o papel:** coral/salmão, verde-garrafa e amarelo-limão, com preto só no detalhe.
    Onde duas tintas se sobrepõem, nasce uma terceira cor (a sobreposição faz parte da paleta).
  - **O selo do disco como moldura:** a capa tem o furo do compacto cortado, e o selo aparece por trás. Aqui, o
    selo de 7" vira a tela de transporte, e o furo central vira o "olho" da interface.
  - **Raios e sol:** o selo fica no centro de raios concêntricos. Na sanfona, o fole faz o mesmo papel: dobras em
    leque saindo do centro.
  - **Padrão repetido:** páginas inteiras de selos e ícones em grade, alternando duas tintas. Serve para o fundo
    das telas e do site.
  - **Letreiro cromado** em script gordo, com contorno e sombra deslocada. Pilhas de caixas de som e raios
    desenhados à mão. Aqui viram caixas de som de forró de rua e o raio do "rojão".
  - **Fotos de produto** (saidandhisproject.bigcartel.com, página do livro): o objeto flutuando sobre um degradê
    coral → creme → amarelo, com grão. A caixa preta com dois raios amarelos cruzados em X. O logo do estúdio em
    letras geométricas de estêncil, com o O feito de círculos concêntricos, como um disco. Lição: **degradê com
    grão no fundo**, **raio em X** como marca, **letra geométrica** para títulos curtos (a script gorda fica
    para o nome grande).
  - **O slipmat zootrópio** (mesma loja, *Jamaican Zoetrope Slipmat*): um disco com anéis concêntricos de
    figurinhas em poses sucessivas (dançarinos, caixas de som, raios, pássaros). Girando na vitrola e filmado
    pelo celular, cada anel vira uma animação. Lição, e a ideia mais forte para a tela: **a tela SELO é um
    zootrópio**. Cada anel é um músico do trio, e só anda quando o instrumento dele toca, no passo do
    andamento. Ver "A tela".
  - **Selos inventados.** Nenhum selo, logo ou nome de gravadora real (nem jamaicana nem brasileira). Os selos
    da SANFONA são fictícios: Discos Mandacaru, Fole de Ouro, Selo Candeeiro, Gravadora Sertão Azul. Nada de
    nomes de canções conhecidas como nome de selo.
- **A sanfona de verdade** (estudo de som e de forma):
  - Palhetas livres de metal, em registros: fagote (16'), clarinete (8'), piccolo (4') e as palhetas de 8'
    desafinadas entre si (tremolo, "musette"), que dão o brilho molhado da sanfona do forró.
  - O **cassotto**: câmara que escurece algumas fileiras.
  - O baixo Stradella: fileiras de baixo e contrabaixo, e de acordes maior, menor, sétima e diminuto, no ciclo de
    quintas.
  - A **sanfona de 8 baixos (pé-de-bode)**, tradição nordestina com os baixos reduzidos, que justifica um baixo
    compacto em 16 pads.
  - O fole: o som só existe enquanto o ar passa; a pressão muda volume, timbre e até um pouco a afinação. A
    virada do fole e o **fole tremido** são parte do sotaque do forró.
- **O trio pé-de-serra:** zabumba (maceta na pele de cima, bacalhau na pele de baixo, a mão abafando) e
  triângulo (a mão abre e fecha o som em todo tempo). Ritmos: baião, xote, xaxado, arrasta-pé; depois coco e
  forró universitário.

## O SMK-37 Pro (o que se sabe, sem medir ainda)

- Mesmo chip do FM-1: JieLi AC791N (WL82), dois núcleos pi32v2. Flash SPI de 1 MiB.
- Tela colorida de 1,54", provavelmente 240×240 com ST7789 (vem do simulador do jellybean-37; a medir).
- DAC 48 kHz e áudio USB. A entrada TRS não serve de MIDI IN (o pino é linha da matriz de teclas).
- 37 teclas com velocidade, 16 pads RGB, 8 knobs, 4 faders, 2 rodas (pitch e modulação).
- Ecossistema: ~39 firmwares para SMK (thefirmwarehub.com/smk37 e genkigenki.github.io/smk37), quase todas com
  três pacotes (SMK-37 Pro, SMK-37 Elite, MKE-P37). Nenhuma é sanfona nem forró (busca de 2026-12-05). A mais
  próxima é a OrGigs (órgãos e "free reeds", só Elite).

## Como o SMK vira sanfona

| Controle | Função |
| --- | --- |
| 37 teclas | Mão direita. Velocidade muda pouco o volume e mais o ataque da palheta (o volume é do fole) |
| 16 pads | Baixos: 8 colunas no ciclo de quintas. Fileira de baixo = baixo (fundamental), fileira de cima = acorde. A cor do pad mostra o tipo do acorde |
| Fader 1 | **FOLE**. Em modo MÃO, mexer o fader é bombear o ar: a velocidade do movimento é a pressão, a virada de direção dá a articulação. Em modo AUTO, o fader é a pressão fixa |
| Faders 2–4 | Mixer: SANFONA, ZABUMBA, TRIÂNGULO |
| Roda de modulação | Fole tremido (o "bellows shake"), na profundidade e velocidade da roda |
| Roda de pitch | Pitch bend curto, como palheta forçada (±1 semitom no máximo) |
| Knob 1 | REGISTRO (7 registros, ver abaixo) |
| Knob 2 | Tipo de acorde da fileira de cima: maior, menor, sétima, diminuto (como escolher a fileira na sanfona) |
| Knob 3 | Janela do ciclo de quintas (para onde as 8 colunas apontam) |
| Knob 4 | CASSOTTO (escurece) |
| Knob 5 | RITMO |
| Knob 6 | ANDAMENTO |
| Knob 7 | SWING / balanço (quanto o trio "deita") |
| Knob 8 | Volume geral |

Os números exatos (quantos pads por fileira, sentido dos faders, faixa das rodas) saem da Fase 0.

### Registros

| Registro | Palhetas | Som |
| --- | --- | --- |
| FAGOTE | 16' | grave e redondo |
| CLARINETE | 8' | o som "seco" |
| PICCOLO | 4' | agudo, fino |
| VIOLINO | 8' + 8' desafinado | tremolo leve |
| MUSETTE | 8' − 8' + 8' | tremolo molhado, o do forró |
| ÓRGÃO | 16' + 4' | oco |
| MASTER | 16' + 8' + 8' + 4' | tudo aberto |

## A tela (240×240)

Linguagem risográfica do livro, traduzida para o forró. Quatro telas:

- **PALCO** (principal): a sanfona de frente. O fole abre e fecha de verdade com a pressão, a grade e os botões
  de registro em cima, o nome do acorde grande em letreiro. Teclas e baixos acendem quando tocam.
- **SELO (zootrópio)**: um compacto girando, com selo inventado no centro e quatro anéis de figurinhas em
  volta: casal dançando xaxado (de fora), sanfoneiro abrindo o fole, zabumbeiro e triangleiro, e um anel de raios
  e mandacarus. Cada anel tem 8 a 12 poses e avança uma pose por passo do ritmo, só quando o instrumento dele
  toca. Ao redor, ritmo e andamento em letra geométrica. No site, a mesma arte vira um **slipmat para imprimir**
  (um PDF em escala de 7" e 12" que anima na vitrola de verdade, filmado pelo celular).
- **BAIXOS**: o mapa dos 16 pads com o ciclo de quintas e o tipo de acorde.
- **REGISTROS**: a grade de botões de registro, como a da sanfona, com o desenho das palhetas abertas.

## A decidir antes da Fase 0

| Código | O quê | Proposta |
| --- | --- | --- |
| D1 | Base | **Do zero sobre fm1-base + felucca-bsp com `BOARD=smk37`**, como as firmwares novas da comunidade fazem. Nenhuma firmware existente tem instrumento parecido para valer um fork. O SDK da JieLi já está em `fm1-rede/sdk`. Verificar na Fase 0 que a felucca-bsp tem mesmo a camada do SMK; se não tiver, usar o kit de port (`fm1-to-smk37`) e o `hello-smk37` |
| D2 | Nome | **SANFONA**. Livre nos dois catálogos do SMK. Pacote `sanfona.fwsc` |
| D3 | Identidade | Os catálogos do SMK não têm regra de número. O que vale é o modelo: o pacote tem que dizer "SMK-37 Pro" para o atualizador da M-VAVE aceitar a firmware de fábrica de volta. Escolher o número na Fase 0, olhando a página de envio do thefirmwarehub |
| D4 | Modelos | **Pro primeiro** (é o seu). Elite e MKE-P37 só depois da 1.0, se der para testar ou alguém se oferecer |
| D5 | Idioma | **Português** na tela e no manual, com inglês no site e no README.en. Proposta, porque é forró; confirmar |
| D6 | Som | **Tudo sintetizado**, nada gravado: palhetas por síntese, zabumba e triângulo por modelo físico simples. Som natural, nunca robótico: variação por nota, força no timbre, tempo de músico, e um teste que mede |
| D7 | Arte | Toda original. Do livro vêm só a técnica (tintas, sobreposição, padrão, selo); nenhum selo, logo ou desenho dele. Nenhum logo de gravadora brasileira real |
| D8 | Licença | GPL-3.0, como a base e o catálogo do SMK |

## Fases

**Fase 0: bancada (com você, no SMK)**
1. Atualizar o SMK para a V016 de fábrica, se não estiver.
2. **Backup completo da flash** (1 MiB). A calibração e o pareamento Bluetooth só existem nele.
3. Toolchain: Docker + `fm1-rede/sdk`. Compilar o `hello-smk37` (ou o equivalente da felucca-bsp).
4. Carregar só na RAM (sem gravar a flash), depois gravar, depois voltar à V016. Anotar cada comando.
5. Uma tela de diagnóstico que mostra cada controle ao mexer: pads (ordem e cor), faders (faixa e sentido), rodas,
   knobs, velocidade das teclas. Preenche a tabela "Como o SMK vira sanfona".
6. Medir espaço livre (flash, RAM, pool) e carga dos dois núcleos com 8 notas tocando.

**Fase 1: a palheta (no Mac)**
Motor de palheta livre em C, com teste host: registros, tremolo, cassotto, ataque com "escorregão" de afinação e
ar, pressão mudando volume e timbre. Teste que mede a variação por nota (como no RIDDIM) e WAVs para ouvir.

**Fase 2: o fole**
Modos AUTO, MÃO e RODA. A física: pressão, virada de direção, fole tremido. No aparelho com o fader de verdade.

**Fase 3: os baixos**
Stradella compactado nos pads, cores, ciclo de quintas, tipos de acorde. Mão esquerda automática: segurar um pad e
o baixo-acorde anda sozinho no ritmo.

**Fase 4: o trio**
Zabumba e triângulo sintetizados, os quatro ritmos, balanço de músico (o triângulo um pouco à frente, a zabumba
deitada), dinâmica e fantasmas.

**Fase 5: a tela**
As quatro telas na linguagem riso. Fontes e padrões gerados por script a partir do mood board, como no MM SOUNDS.

**Fase 6: memória e MIDI**
Presets (registro + ritmo + andamento), salvar, MIDI OUT por USB e Bluetooth, áudio USB.

**Fase 7: 1.0**
Site com o mood board como home, instalador, guia, READMEs PT e EN, release e envio ao thefirmwarehub. Extra: o
slipmat zootrópio para imprimir, gerado da mesma arte da tela SELO.

## Riscos

- Não há MIDI IN pelo TRS. Tudo bem: a SANFONA é um instrumento para tocar no próprio teclado.
- A recuperação de um SMK travado ainda não foi testada pela comunidade (o `jl-uboot-tool` foi feito no FM-1).
  Por isso o backup vem antes de tudo, e a primeira gravação é só em RAM.
- Polifonia: 8 notas × até 4 palhetas + baixo + acorde + trio pode ser pesado. A Fase 0 mede o núcleo de áudio, e
  a Fase 1 mede o custo de cada palheta no host.
