# Nova Toolbar

## Objetivo

Trocar a pilha vertical de ícones por uma toolbar inferior com ilustrações das ferramentas e reorganizar os demais controles nos cantos da tela, seguindo o design do [Figma](https://www.figma.com/design/2dxkr8UKngsyEvlXleH10R/Untitled?node-id=1-2).

## Problema

Hoje todas as ferramentas (Selecionar, Nota, Lápis, Caneta tinteiro, Marca-texto, Borracha) ficam empilhadas no canto superior esquerdo, com as paletas de cor intercaladas entre os botões. O zoom fica no canto inferior direito e oferece só −/reset/+. Ferramentas e navegação se misturam, a pilha cresce a cada ferramenta nova, e não existe forma de enquadrar o conteúdo nem de ir direto para um nível fixo de zoom.

## Solução

- **Toolbar inferior central** com as ferramentas como ilustrações ([node 1-168](https://www.figma.com/design/2dxkr8UKngsyEvlXleH10R/Untitled?node-id=1-168)): Nota, Lápis, Caneta tinteiro, Marca-texto, Borracha ([node 1-625](https://www.figma.com/design/2dxkr8UKngsyEvlXleH10R/Untitled?node-id=1-625)).
  - Hover: tooltip + a ilustração sobe levemente.
  - Ativa: permanece elevada (variante `activated`).
- **Bloco de cores**: pílula com as 7 cores de traço acima da toolbar, só para Lápis, Caneta tinteiro e Marca-texto.
- **Seleção implícita**: o botão Selecionar sai da interface. Clicar na ferramenta ativa a desliga e volta para seleção; `V` e `Esc` continuam valendo.
- **Canto superior esquerdo**: Novo quadro + Compartilhar numa pílula.
- **Canto superior direito**: pílula Desfazer/Refazer + pílula de zoom (−, 100%, +).
- **Botão 100%** abre um Dropdown ([node 1-477](https://www.figma.com/design/2dxkr8UKngsyEvlXleH10R/Untitled?node-id=1-477)): Zoom in `⌘+`, Zoom out `⌘-`, Zoom to fit, separador, Zoom to 50% / 100% `⌘0` / 200%.
- **IconButton** de 40px com estados default/hover/pressed ([node 1-124](https://www.figma.com/design/2dxkr8UKngsyEvlXleH10R/Untitled?node-id=1-124)).
- **Tooltip** com badge de atalho ([node 1-139](https://www.figma.com/design/2dxkr8UKngsyEvlXleH10R/Untitled?node-id=1-139)).

Alternativa descartada: manter o botão Selecionar — o Figma não o prevê, e o toggle da ferramenta ativa já devolve o quadro à seleção.

## Usuários

Quem usa o quadro no desktop (mouse/teclado) e no toque. No toque, o grupo de zoom continua oculto (a pinça faz esse trabalho); desfazer/refazer continua visível.

## Fluxo principal

1. A pessoa passa o mouse sobre uma ferramenta: aparece o tooltip com o atalho e a ilustração sobe.
2. Clica no Lápis: ele fica elevado e o bloco de cores abre acima da toolbar.
3. Escolhe a cor e desenha.
4. Clica no Lápis de novo: ele desce, o bloco fecha e o quadro volta para seleção.
5. Clica em 100% → o dropdown abre → escolhe "Zoom to fit" → o quadro enquadra todo o conteúdo.

## Critérios de aceite

- As 5 ferramentas aparecem na toolbar inferior central e o SelectButton não existe mais na UI.
- Hover eleva a ilustração e mostra o tooltip; a ferramenta ativa fica elevada; a animação respeita `prefers-reduced-motion`.
- O bloco de cores aparece acima da toolbar só com uma ferramenta de traço ativa.
- Os cantos superiores seguem o layout do Figma (node 1-2).
- O dropdown de zoom funciona com mouse e teclado (setas, Enter, Esc, foco volta ao gatilho).
- Os atalhos `⌘+`, `⌘-` e `⌘0` funcionam (Ctrl fora do Mac).
- Zoom to fit enquadra todo o conteúdo; com o quadro vazio, volta para 100%.
- Todos os textos novos existem em en e pt.

## Fora do escopo

- Escolher a cor da nota pela toolbar (continua via seleção).
- Controles de zoom no toque.
- Novas ferramentas.
- Dark mode.

## Dependências

- Exportar do Figma os assets das ilustrações.

## Métricas de sucesso

- Qualitativo: paridade visual com o Figma, aprovada em revisão no desktop e no toque.
- Quantitativo: suíte de testes verde, com testes novos cobrindo o dropdown, o zoom e a toolbar.

---

## Plano de execução

- **Milestone:** [Nova Toolbar](https://github.com/mateusvillain/virtualnotes/milestone/5)
- **Epics:**
  - #128 Toolbar de ferramentas ilustradas
  - #129 Controles nos cantos
  - #130 Dropdown de zoom
