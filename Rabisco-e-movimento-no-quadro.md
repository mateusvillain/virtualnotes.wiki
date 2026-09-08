# Rabisco e movimento no quadro

## Objetivo

Dar ao quadro duas capacidades que hoje faltam: desenhar à mão livre sobre ele e
posicionar e mover o que está nele com precisão. Hoje o quadro só aceita notas, e elas só
se movem arrastando com o mouse.

## Problema

O quadro é uma superfície de pensamento, mas só aceita um tipo de marca. Circular um grupo
de notas, ligar duas com uma seta ou anotar algo que não cabe num retângulo é impossível —
a pessoa sai da ferramenta para fazer isso em outra.

E o teclado, que já cria (`N`) e salva (`Ctrl`/`⌘`+`S`), não posiciona nem move: `N` joga a
nota no centro da tela, num lugar que ninguém escolheu, e mover exige voltar ao mouse.

## Solução

Um **modo lápis** (`P`) que transforma o arrastar em traço, com a paleta das notas mais o
preto como padrão. Os traços entram no modelo do board, então sobrevivem ao autosave e
viajam no link.

Como o board é serializado dentro da URL (#11), cada traço passa por **simplificação
(Ramer–Douglas–Peucker) e arredondamento de coordenadas** antes de ser gravado — sem isso,
dois rabiscos estouram o limite que a #23 avisa.

Do outro lado, `N` deixa de criar às cegas: mostra uma **nota translúcida seguindo o
cursor** e só a fixa no clique. E as **setas do teclado** movem o que está selecionado,
notas ou traços.

Alternativas descartadas: rabisco efêmero (só na sessão) foi descartado porque quem
rabiscasse e compartilhasse perderia o desenho, e o board deixaria de ser "o que está na
tela"; gravar todos os pontos sem simplificar foi descartado porque poucos traços já
tornam o link grande demais para compartilhar.

## Usuários

Quem já usa o quadro para pensar, em grupo ou sozinho. Ganham duas coisas: expressar o que
não cabe num retângulo, e ajuste fino de posição sem trocar de dispositivo de entrada —
relevante em especial para quem navega por teclado, que hoje não tem como mover nada.

## Fluxo principal

1. A pessoa aperta `P`. Um indicador mostra que o modo lápis está ligado e o cursor muda.
2. Arrasta sobre o quadro e o traço aparece acompanhando o ponteiro.
3. Ao soltar, o traço é simplificado, ganha ordem de empilhamento e entra no board.
4. Escolhe outra cor na paleta; o próximo traço sai nela. O padrão é o preto.
5. Aperta `P` de novo (ou `Esc`) e volta a selecionar.
6. Aperta `N`: uma nota translúcida acompanha o cursor. Clica e ela é fixada ali, pronta
   para escrever. `Esc` cancela sem criar nada.
7. Seleciona notas e traços e ajusta a posição com as setas do teclado.
8. `Ctrl`/`⌘`+`S` salva o quadro; o link devolvido carrega notas **e** traços.

No toque, um dedo desenha enquanto o modo lápis está ligado; dois dedos continuam
navegando e dando zoom (#57, #61).

## Critérios de aceite

- `P` liga e desliga o modo lápis, com indicação visível de que está ligado.
- Um traço desenhado sobrevive a recarregar a página e a abrir o link compartilhado.
- A paleta oferece as seis cores das notas mais o preto, que é a cor padrão.
- Traços podem ser selecionados, apagados com `Delete`/`Backspace` e movidos com as setas.
- `N` mostra a nota translúcida sob o cursor e só cria no clique; `Esc` cancela.
- As setas movem qualquer seleção, incluindo notas e traços misturados.
- O onboarding anuncia `P` na lista de teclado, nos dois idiomas.
- Um board com traços continua avisando quando fica grande demais (#23), em vez de falhar.
- Boards gravados antes desta mudança continuam abrindo normalmente.

## Fora do escopo

- Borracha dedicada — apagar é selecionar e usar `Delete`.
- Espessura, opacidade ou estilo de traço configuráveis.
- Formas (retas, setas, retângulos) e reconhecimento de desenho.
- Redimensionar ou rotacionar traços.
- Desfazer/refazer.
- Exportar traços no Markdown (#4).

## Dependências

Nenhuma externa. Internamente, a mudança do `Board` (`src/lib/board/types.ts`, `schema.ts`
e `docs/board-format.md`) é o artefato que a maior parte do resto espera, com bump de
`SCHEMA_VERSION` e leitura compatível de boards gravados na versão anterior.

## Métricas de sucesso

- Qualitativo: boards compartilhados passam a conter traços.
- Quantitativo: nenhum aumento na taxa de `413` do `POST /api/boards` depois da mudança —
  é o sinal de que a simplificação está segurando o tamanho do link.

---

## Plano de execução

- **Milestone:** a preencher após a publicação
- **Epics:** a preencher após a publicação
