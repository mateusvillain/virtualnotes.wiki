# Espessura e Opacidade

## Objetivo

Permitir escolher a espessura e a opacidade do próximo traço de Lápis, Caneta tinteiro e Marca-texto pela toolbar, seguindo o componente `Toolbar` do [Penpot](https://design.penpot.app/#/workspace?team-id=49b00968-4f7f-8030-8005-6a11a2f3296a&file-id=a5ac146a-5787-80fa-8008-b5f96e60241c&page-id=ec93dfe6-65cd-80bd-8008-b5f94b6c845a&board-id=1e957140-379f-520a-a246-3a9f37f321fe) e a [aplicação na tela](https://design.penpot.app/#/workspace?team-id=49b00968-4f7f-8030-8005-6a11a2f3296a&file-id=a5ac146a-5787-80fa-8008-b5f96e60241c&page-id=ec93dfe6-65cd-80bd-8008-b5f94b6c845a&board-id=b2c9ceb5-f0e9-5d6b-b95f-5a1275a567cd).

## Problema

Hoje espessura e opacidade são fixas por ferramenta: lápis com 2 unidades, caneta tinteiro entre 1 e 5 (pena caligráfica), marca-texto com 16 unidades a 35% de opacidade (`stroke-geometry.ts`, `Strokes.tsx`). Quem quer um destaque mais fraco, um traço de título mais grosso ou uma anotação mais discreta não tem como. O traço do board também não guarda nada disso: guarda só `color` e `tool`.

## Solução

- **Seção Color Controls na toolbar** (variante `default`): uma terceira seção à direita da pílula, separada das ferramentas por divisores verticais em gradiente (`#ddd`, 0→1→0, 24px de altura). Ela tem dois botões de 36px: um círculo com a cor atual e um ícone de rabisco.
- **Bloco de cores vira popover** (variante `activated`): o círculo abre e fecha o bloco das 7 cores, que deixa de aparecer sozinho ao ligar a ferramenta. A cor marcada aparece maior (28px contra 24px).
- **Painel de traço** (variante `Variant3`): o rabisco abre um painel de 304×52px (raio 8) com dois sliders:
  - **Espessura**: trilha `#d9d9d9` com preenchimento `#43a7ee`.
  - **Opacidade**: trilha xadrez com o gradiente da cor atual.
  - Alça de 8×14px nos dois.
- **Os dois popovers** são não modais. Fecham com Esc ou clique fora, o foco volta ao gatilho e só um fica aberto por vez.
- **Com Nota, Borracha ou nenhuma ferramenta**, os controles ficam visíveis e desabilitados, e a pílula não muda de largura.
- **Valores por ferramenta, em passos.** Cada ferramenta de traço guarda a própria espessura e a própria opacidade, como já guarda a cor. Os valores valem para o **próximo** traço e duram só a sessão.
- **Espessura como multiplicador** da base de cada ferramenta, para que a pena da caneta tinteiro continue proporcional.
- **Opacidade de 5% a 100%**, em passos de 5%. Lápis e caneta começam em 100% e o marca-texto em 35%, como hoje. A opacidade é aplicada ao traço inteiro, para que o traço que cruza a si mesmo não escureça.
- **Formato do board:** o traço ganha `w` e `o`, índices nas listas de passos, **omitidos quando são o padrão da ferramenta**. Um board só com valores padrão gera o mesmo link de hoje. `SCHEMA_VERSION` sobe para `4` pela regra do `docs/board-format.md`: uma v3 desenharia o traço grosso fino, sem avisar.

Alternativas descartadas:
- **Valores contínuos:** mais bytes no link por um ganho que não se vê.
- **Valor global para as três ferramentas:** o marca-texto precisa de padrões próprios.

## Usuários

Quem anota no quadro com as ferramentas de traço. Ganha controle sobre o peso visual do que desenha: traço fino para anotar, grosso para destacar, marca-texto mais leve ou mais forte.

## Fluxo principal

1. A pessoa liga o Lápis e os botões de cor e de rabisco se habilitam.
2. Clica no rabisco e o painel abre acima da toolbar, com os valores do Lápis.
3. Arrasta os sliders (ou usa as setas do teclado).
4. Desenha. A prévia e o traço final saem com a espessura e a opacidade escolhidas.
5. Troca para o Marca-texto e os sliders passam a mostrar os valores dele.
6. Clica no círculo de cor. O painel de traço fecha e o bloco de cores abre.
7. Liga Nota ou Borracha, os popovers fecham e os controles ficam desabilitados.
8. Recarrega a página ou abre o link, e os traços mantêm espessura e opacidade.

## Critérios de aceite

- Espessura e opacidade ficam gravadas no traço e sobrevivem a recarregar e a abrir pelo link.
- Um board da v3 abre igual.
- Um traço com valores padrão não grava `w` nem `o`.
- Um board da v5 em diante é recusado, como hoje.
- Clique, seleção por retângulo e borracha acertam a borda visível de traços grossos.
- O bloco de cores só abre pelo círculo de cor e não aparece mais sozinho.
- Os popovers fecham com Esc ou clique fora, o foco volta ao gatilho e nunca ficam dois abertos.
- Os sliders funcionam pelo teclado (setas, Home e End) e anunciam o valor.
- Com Nota, Borracha ou sem ferramenta, os dois botões ficam desabilitados.
- Paridade visual com as três variantes do Penpot.

## Fora do escopo

- Aplicar cor, espessura ou opacidade a traços já selecionados.
- Atalhos de teclado para espessura e opacidade.
- Guardar os valores escolhidos entre sessões.
- Pressão da caneta ou do stylus.
- Opacidade de post-it.
- Espessura da borracha.

## Dependências

Nenhuma externa. O `Dropdown` da #135 é outro componente (`role="menu"`) e não bloqueia este plano.

## Métricas de sucesso

- Qualitativo: paridade visual com as três variantes do Penpot, aprovada em revisão.
- Quantitativo: teste que garante que o link de um board só com valores padrão é idêntico ao da v3, e suíte verde com testes novos para o slider, o popover e o contrato.

---

## Plano de execução

- **Milestone:** [Espessura e opacidade do traço](https://github.com/mateusvillain/virtualnotes/milestone/6)
- **Epics:**
  - #150 Traço com espessura e opacidade
  - #151 Controles de cor na toolbar
  - #152 Painel de espessura e opacidade
