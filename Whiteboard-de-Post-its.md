# Whiteboard de Post-its

## Objetivo

Oferecer um whiteboard de anotações em post-its que funciona no primeiro clique, sem
cadastro e sem onboarding: a pessoa abre a URL, dá um duplo clique e já está escrevendo.
O board de trabalho vive localmente no navegador, e compartilhar é uma ação explícita que
gera um link público independente.

## Problema

Ferramentas de anotação visual (Miro, FigJam, Notion) resolvem o caso pesado, mas cobram
um pedágio alto para o caso leve: criar conta, criar workspace, criar arquivo, convidar
gente. Para "jogar cinco ideias soltas na tela e mandar para alguém", esse pedágio é maior
que a tarefa em si. O resultado é que esse uso acaba caindo em bloco de notas ou mensagem
para si mesmo, onde se perde o arranjo espacial — que é justamente o valor do post-it.

## Solução

Uma SPA de página única onde o canvas é o produto. Enquanto o usuário trabalha, todo o
estado do board (post-its, posição, tamanho, cor, texto, ordem) é salvo automaticamente
em `IndexedDB`, sem exigir nenhuma ação — isso é apenas a cópia local em edição.

Quando o usuário aciona "Compartilhar", o board atual é enviado a um backend mínimo
(Vercel Functions + Turso), que gera um identificador aleatório e retorna uma URL pública
(`/board/:id`). Qualquer pessoa com essa URL abre exatamente aquele documento — sem
autenticação, sem restrição de acesso, como um arquivo compartilhado.

Não existe colaboração em tempo real nem edição sincronizada: quem abre um link
compartilhado recebe uma cópia independente. Editar essa cópia não altera o documento
original; compartilhar a cópia editada gera um novo board, com novo identificador e nova
URL. Não existe conceito de usuário, conta, permissões ou dono do documento.

Alternativas descartadas: serializar e comprimir o board inteiro no fragmento da URL
(esbarra no limite prático de ~2000 caracteres dos navegadores, o que não sustenta boards
grandes e falha silenciosamente ao ser compartilhado); manter o estado só em `localStorage`
(quebra o requisito de link compartilhável, já que nada sai da máquina do usuário).

## Usuários

- **Pensador solo** — quer descarregar ideias rápido, espacialmente, sem fricção. Ganha
  um canvas instantâneo que nunca perde conteúdo enquanto trabalha nele.
- **Quem compartilha um rascunho** — quer mandar um agrupamento de ideias para alguém sem
  pedir que a pessoa crie conta. Ganha um link que abre o board exatamente como estava no
  momento do compartilhamento.
- **Quem quer levar o conteúdo embora** — precisa que as anotações não fiquem presas na
  ferramenta. Ganha exportação em Markdown.

## Fluxo principal

1. Usuário abre a aplicação em uma URL limpa e vê um whiteboard vazio em light mode.
2. Dá um duplo clique com o botão esquerdo em qualquer ponto do canvas; um post-it é criado
   naquela posição, já em modo de edição com o cursor ativo.
3. Digita a anotação (texto simples, múltiplas linhas) e clica fora para confirmar.
4. Arrasta o post-it para reposicioná-lo, redimensiona pelo canto, e escolhe uma das cores
   predefinidas na paleta do post-it.
5. Repete a criação para outras anotações; usa scroll/atalhos/controles para dar zoom e
   arrasta o fundo para navegar pelo board.
6. Seleciona um ou mais post-its e pressiona `Delete` para removê-los.
7. Enquanto trabalha, o board é salvo automaticamente em `IndexedDB`, sem exigir ação.
8. Quando quer compartilhar, aciona "Compartilhar"; a aplicação envia o board atual ao
   backend, que retorna um link público (`/board/:id`), e o usuário copia ou envia esse
   link.
9. Quem abre esse link recebe uma cópia independente do board, idêntica ao momento do
   compartilhamento; editar essa cópia não altera o documento original, e compartilhá-la
   de novo gera um novo link.
10. A qualquer momento, o usuário aciona "Exportar Markdown" e baixa um `.md` com todas as
    anotações.

Fluxos alternativos relevantes:
- Abrir a raiz sem ter compartilhado nada restaura o último board de trabalho salvo em
  `IndexedDB`, se existir.
- Abrir um link de board inexistente, removido ou com identificador malformado exibe uma
  página amigável de "não encontrado" (nunca um erro técnico), com as ações "criar um novo
  whiteboard" e "voltar para a página inicial". O conteúdo local em `IndexedDB` não é
  carregado automaticamente nessa página.

## Critérios de aceite

- [ ] A aplicação é utilizável sem qualquer cadastro, login ou identificação.
- [ ] Duplo clique com o botão esquerdo no canvas cria um post-it na posição do cursor, já
      em modo de edição.
- [ ] Post-its aceitam texto simples multi-linha, sem formatação rica.
- [ ] Post-its podem ser arrastados e soltos em qualquer posição do canvas.
- [ ] Post-its podem ser redimensionados, respeitando um tamanho mínimo.
- [ ] Cada post-it pode assumir qualquer uma das 6 cores predefinidas do sistema.
- [ ] Clicar em um post-it o traz para a frente dos demais (z-index).
- [ ] É possível selecionar múltiplos post-its (shift-clique e retângulo de seleção).
- [ ] A tecla `Delete` remove o(s) post-it(s) selecionado(s).
- [ ] O canvas suporta pan (arrastar o fundo) e zoom in/out, com limites definidos.
- [ ] O board de trabalho é salvo automaticamente em `IndexedDB` a cada alteração.
- [ ] Recarregar a página sem ter compartilhado restaura o último board salvo localmente.
- [ ] Acionar "Compartilhar" envia o board ao backend e retorna uma URL pública
      (`/board/:id`) que reconstrói o board de forma idêntica para qualquer pessoa que a
      abrir.
- [ ] Editar uma cópia aberta via link compartilhado nunca altera o board original;
      compartilhar essa cópia gera um novo board com novo identificador.
- [ ] Um link de board inexistente, removido ou malformado resulta em página amigável de
      "não encontrado" — nunca um erro técnico — com as ações "criar novo whiteboard" e
      "voltar para a página inicial", e o backend responde `404` de forma idêntica para
      todos esses casos.
- [ ] Existe uma ação que exporta todos os post-its em um arquivo Markdown.
- [ ] A interface é light mode, moderna, e responde adequadamente em telas de desktop.

## Fora do escopo

- Dark mode.
- Colaboração em tempo real / edição sincronizada de um mesmo board compartilhado.
- Imagens, anexos ou qualquer mídia dentro dos post-its.
- Conexões, setas ou linhas entre post-its.
- Contas de usuário, autenticação e permissões.
- Formatação rica (negrito, itálico, listas) dentro do post-it.
- Múltiplos boards nomeados gerenciados dentro da mesma sessão.
- Exclusão ou expiração de boards já compartilhados.
- Suporte a toque/mobile como caso de uso primário.

## Dependências

- Hospedagem na Vercel (Vercel Functions para o backend da API).
- Turso (SQLite gerenciado, plano gratuito) como armazenamento permanente dos boards
  compartilhados — tabela única `boards` (`id`, `content` JSON, `created_at`).
- O backend deve permanecer o mais simples possível: sem serviços pagos, sem Object
  Storage nesta primeira versão, sem autenticação.

## Métricas de sucesso

- Tempo entre abrir a aplicação e ter o primeiro post-it com texto: abaixo de 10 segundos
  para um usuário novo, medido em teste de uso informal com 3 pessoas.
- Round-trip de compartilhamento (compartilhar → abrir o link em outra sessão) sem perda
  em 100% dos casos de teste automatizado.
- Abrir um link inválido nunca expõe erro técnico nem detalhes internos da aplicação.
- Lighthouse Performance e Accessibility acima de 90 na página principal.

---

## Plano de execução

- **Milestone:** [Whiteboard de Post-its](https://github.com/mateusvillain/digitalnotes/milestone/1)
- **Epics:**
  - [#5 — Fundação do app e canvas](https://github.com/mateusvillain/digitalnotes/issues/5)
  - [#2 — Ciclo de vida do post-it](https://github.com/mateusvillain/digitalnotes/issues/2)
  - [#3 — Persistência e link compartilhável](https://github.com/mateusvillain/digitalnotes/issues/3)
  - [#4 — Exportação em Markdown](https://github.com/mateusvillain/digitalnotes/issues/4)
- **Fila pronta para começar:** [issues sem bloqueio](https://github.com/mateusvillain/digitalnotes/issues?q=is%3Aopen+milestone%3A%22Whiteboard+de+Post-its%22+-label%3Ablocked+-label%3Aepic)
