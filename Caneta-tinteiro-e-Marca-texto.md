# Caneta tinteiro e Marca-texto

## Objetivo

Acrescentar duas ferramentas de desenho ao lado do lápis: a **caneta tinteiro** (Fountain
Pen), com traço de pena caligráfica, e o **marca-texto** (Highlighter), que destaca o que
está no quadro sem cobrir.

## Problema

Hoje o quadro tem um único tipo de traço: espessura fixa de 2 unidades, sempre opaco. Não
há como dar ênfase caligráfica a uma anotação, nem como marcar uma região do quadro sem
esconder o que está embaixo dela — um rabisco grosso por cima de uma área tapa o conteúdo
em vez de destacá-lo.

## Solução

- **Caneta tinteiro:** pena em ângulo fixo de 45°. O traço engrossa ou afina conforme a
  direção do movimento, como uma pena de verdade. A espessura é derivada na renderização a
  partir dos pontos e do ângulo — nada de largura por ponto é gravado no board.
- **Marca-texto:** traço largo e translúcido, desenhado **atrás** dos demais traços. Os
  post-its já ficam por cima de todos os traços, então o marca-texto nunca cobre texto.
- **Cores:** as três ferramentas usam a mesma paleta de sete cores do lápis
  (`STROKE_COLORS`). Cada ferramenta lembra a própria cor durante a sessão: lápis e caneta
  tinteiro nascem em **preto**, o marca-texto nasce em **amarelo**.
- **Barra e atalhos:** um botão próprio para cada ferramenta na pilha lateral, com atalho
  próprio — **F** para a caneta tinteiro, **H** para o marca-texto — no mesmo padrão do
  lápis (`P`).
- **Formato do board:** o traço ganha um campo com o tipo de ferramenta, omitido quando é
  lápis — boards antigos continuam abrindo e links só com lápis não crescem. A
  `SCHEMA_VERSION` sobe de 2 para 3, pela regra de `docs/board-format.md`: um app antigo
  mostraria o marca-texto como uma linha fina e opaca, errando o desenho em silêncio.

Alternativas descartadas: espessura por pressão da stylus ou por velocidade (preferimos a
pena caligráfica, que funciona igual com mouse, dedo e caneta); cor compartilhada entre as
ferramentas (o marca-texto em amarelo e a caneta em preto são usos diferentes, e trocar
uma não deveria mexer na outra).

## Usuários

Quem usa o quadro — no desktop com mouse ou trackpad, e no toque desenhando com um dedo
(#71). Não há distinção de papel: o quadro não tem login.

## Fluxo principal

1. A pessoa aperta `F` (ou clica no botão da caneta tinteiro). O botão fica pressionado e
   a paleta aparece, marcada em preto.
2. Ela escreve no quadro; o traço sai com espessura variando conforme a direção.
3. Ela aperta `H`. A paleta passa a mostrar o amarelo; o traço sai largo, translúcido e
   atrás do rabisco que ela acabou de fazer.
4. Ela troca a cor do marca-texto para verde e volta para a caneta tinteiro: a caneta
   continua em preto.
5. `Esc` volta para a seleção. Borracha, seleção, mover, desfazer, copiar e compartilhar
   funcionam com os traços novos, e o link reabre com o mesmo desenho.

## Critérios de aceite

- A caneta tinteiro desenha com espessura variando pela direção (pena a 45°).
- O marca-texto desenha largo, translúcido e atrás dos outros traços; post-its continuam
  por cima de tudo.
- As duas ferramentas aceitam as sete cores da paleta do lápis.
- Lápis e caneta tinteiro começam em preto; o marca-texto começa em amarelo; cada uma
  mantém a própria cor durante a sessão.
- `F` e `H` alternam os modos; `Esc` volta para a seleção; os botões têm `aria-pressed`,
  dica com o atalho e `aria-keyshortcuts`.
- Borracha e seleção acertam os traços novos pela área de tinta real deles.
- Desfazer/refazer, copiar/colar, duplicar, mover, redimensionar, autosave e link
  compartilhado preservam o tipo de ferramenta do traço.
- Boards v1 e v2 abrem sem mudança e sem aviso.
- Um board só com traços de lápis gera exatamente o mesmo link de antes.

## Fora do escopo

- Pressão ou velocidade da stylus.
- Ângulo da pena configurável, ou espessura escolhida pela pessoa.
- Lembrar a cor de cada ferramenta entre sessões.
- Anunciar `F` e `H` no onboarding.
- Trocar a ferramenta de um traço já desenhado.

## Dependências

Nenhuma externa. Constrói sobre o que o milestone "Rabisco e movimento no quadro" entregou
(traços no board, modo lápis, paleta de traço, borracha).

## Métricas de sucesso

- Quantitativo: o link de um board só com traços de lápis tem o mesmo tamanho antes e
  depois da mudança — verificado por teste.
- Qualitativo: aprovação visual em revisão, no desktop e no toque.

---

## Plano de execução

- **Milestone:** [Caneta tinteiro e Marca-texto](https://github.com/mateusvillain/virtualnotes/milestone/4)
- **Epics:**
  - #107 Traço com tipo de ferramenta
  - #108 Caneta tinteiro
  - #109 Marca-texto
