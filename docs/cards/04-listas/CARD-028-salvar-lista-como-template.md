---
id: CARD-028
titulo: Salvar lista como template
demanda: mvp
contexto: listas
tipo: feature
camadas: [front]
complexidade: P
prioridade: mvp
incerteza: baixa
modelo_sugerido: sonnet
status: em_andamento
requisitos: [RF25, RN21, RN08, RN11, RNF08, RT07, RT08, RT09, RT10]
telas: [T03, T05]
depende_de: [CARD-007, CARD-010]
origem: [refinamento (revisão 11/12/2026), especificacao v1]
---

# CARD-028 — Salvar lista como template

## Contexto
Às vezes uma lista montada à mão, ou ajustada depois de gerada, fica melhor que o template de origem, e hoje não há como reaproveitá-la como base. A revisão de 11/12/2026 do refinamento trouxe "Salvar como template" (RF25): a partir de uma lista, cria-se um template **novo**, independente, com cópia de todos os itens.

## Objetivo
Acrescentar ao menu "⋮" do detalhe da lista (T03) a ação "Salvar como template", que pede o nome e cria o template, sem alterar a lista. Os botões − / + do editor são outro card (CARD-027).

## Detalhamento técnico
- **`src/model.js`:** nova fábrica pura (ADR-03 da spec), espelhando `listFromTemplate`:
  ```js
  /** RN21/RN08: new, independent template; items get a new id, no `checked`, same `order`. */
  export function templateFromList(list, name)
  ```
  Montar sobre `createTemplate(name)` e preencher `items` com `{ id: crypto.randomUUID(), name, quantity, unit, priceCents, order }` de **todos** os itens da lista, marcados ou não. Não copiar `checked`. Manter o `order` original, que é a ordem de inserção, não a ordem exibida. O template não guarda de qual lista veio.
- **`src/ui/actionSheet.js`** (ADR-04): a ação ganha a propriedade opcional `disabled`. Com `disabled: true`, o botão recebe o atributo `disabled` e as classes `disabled:opacity-50 disabled:cursor-not-allowed`, sempre como strings completas. O handler de clique ignora ações desativadas, por garantia. Os chamadores atuais (sem `disabled`) não mudam, nem visual nem comportamento.
- **`src/views/list.js`:**
  - **Menu (RT07):** em `openActionSheet` do botão `[data-menu]`, as ações ficam: Renomear, **Salvar como template** (`disabled: list.items.length === 0`) e Excluir lista, nessa ordem.
  - **Ação (RT08):** função `saveAsTemplate()`, no padrão de `rename()`/`remove()`, com a mesma trava `busy`.
    1. Pedir o nome: `promptText({ title: 'Salvar como template', label: 'Nome do template', value: list.name, confirmLabel: 'Criar template' })`. O `promptText` já valida o nome vazio ("Informe um nome.") e já vem com o texto selecionado.
    2. Se o usuário cancelar (`null`), não fazer nada.
    3. Com o nome, `await putTemplate(templateFromList(list, name))` (importar `putTemplate` de `../db.js`).
    4. Mostrar `showToast({ message: \`Template '${name}' criado.\` })`. O usuário continua na lista, e a lista **não** é alterada nem regravada (não chamar `save()`/`persist()`).
  - **Falha (RT09):** se o `putTemplate` falhar, mostrar `showToast({ message: 'Não foi possível criar o template.' })`. Nada muda na lista.
- O template aparece no topo da aba Templates sozinho (`getAllTemplates` ordena por `updatedAt` decrescente). Não há mudança em `views/templates.js` nem no IndexedDB.
- **CSS (RT10):** recompilar o `styles/output.css` por causa das classes `disabled:`: `./tailwindcss.exe -i styles/input.css -o styles/output.css --minify`.
- **Sem arquivo novo**, então o `APP_SHELL` do `sw.js` não muda.

## Critérios de aceite
- [ ] O menu "⋮" da lista mostra, nesta ordem: Renomear, Salvar como template, Excluir lista.
- [ ] Numa lista sem itens, "Salvar como template" aparece desativado (esmaecido e sem efeito ao tocar). Os outros menus do app (ordenação das listas, menu do template) continuam iguais.
- [ ] Dado a lista "11/12/2026" com 12 itens (8 marcados, 10 com valor), quando o usuário escolhe "Salvar como template", então abre o painel "Salvar como template" com o campo "Nome do template" preenchido com "11/12/2026" e o botão "Criar template".
- [ ] Ao confirmar, aparece o aviso "Template '11/12/2026' criado." e o usuário continua na lista, que segue igual: mesmos itens, marcações e nome.
- [ ] Na aba Templates, o template novo aparece no topo com 12 itens. Ao abri-lo, cada item tem o mesmo nome, quantidade, unidade e valor da lista, os sem valor continuam sem valor, nenhum aparece marcado, e a ordem é a de inserção na lista.
- [ ] Editar um item do template novo não muda a lista, e editar a lista não muda o template (RN08).
- [ ] Com o nome editado para "Feira do mês", o template é criado com esse nome. Com o nome apagado, aparece "Informe um nome." e nada é criado. Cancelar o painel não cria nada.
- [ ] Um nome igual ao de um template existente é aceito (dois templates com o mesmo nome).
- [ ] Se a gravação falhar, aparece "Não foi possível criar o template." e a lista não muda.
- [ ] Gerar uma lista nova a partir do template criado (Nova lista) traz os 12 itens desmarcados.

## Como testar
**Validação manual (usuário)**
1. Abra o app pelo Live Server, com "Update on reload" marcado em DevTools › Application › Service Workers.
2. Crie uma lista em branco, abra o menu "⋮" e confira a ordem das opções e "Salvar como template" desativado. Abra o menu de ordenação na tela Listas e o menu de um template, e confira que não mudaram (critérios 1 e 2).
3. Adicione itens à lista: alguns com valor, outros sem, alguns em `kg`. Marque parte deles (critério 3, com os números da sua lista).
4. Escolha "Salvar como template" e confira o painel, o nome sugerido e o botão (critério 3).
5. Confirme e confira o aviso e a lista intacta (critério 4).
6. Vá à aba Templates, abra o template novo e compare item a item com a lista: valores, sem marcação, ordem (critério 5).
7. Edite um item no template e volte à lista. Edite um item da lista e volte ao template (critério 6).
8. Repita a ação com o nome "Feira do mês", depois com o nome apagado, depois cancelando o painel (critério 7).
9. Repita com o nome de um template que já existe (critério 8).
10. Para simular a falha: no DevTools › Sources, ponha um breakpoint em `putTemplate` (`src/db.js`) e, ao parar, rode `throw new Error('teste')` no console. Ou apague o banco em Application › IndexedDB com a lista aberta. Confira a mensagem (critério 9).
11. Em Listas, toque em "+", escolha o template novo e crie a lista (critério 10).

**Testes automatizados**
Nenhum: o projeto não usa testes automatizados (CLAUDE.md, "No unit tests").

## Observações
- Os textos do painel e dos avisos são premissas da spec (§17). O refinamento deixou os textos para a implementação, e o usuário escolheu o aviso sem botão "Abrir" (especificacao PEND-02, resolvida).
- O `order` dos itens copiados mantém os valores originais da lista, mesmo com buracos (ex.: 0, 2, 5) de itens excluídos. A ordem relativa é o que importa, e `nextOrder` continua funcionando.

## Pendências
- [CARD-007 — Detalhe do template](../03-templates/CARD-007-detalhe-do-template.md) (concluído)
- [CARD-010 — Detalhe da lista](CARD-010-detalhe-da-lista.md) (concluído)

## Fora do escopo
- Atualizar ou substituir os itens de um template existente a partir da lista (não-objetivo).
- Escolher quais itens vão para o template, por exemplo só os marcados (não-objetivo).
- Botão "Abrir" no aviso, ou navegar para o template criado.
- Vincular lista e template, ou registrar no template de qual lista ele veio.
- Botões − / + do editor de item (CARD-027).

## Referências
- Refinamento: RF25, RN21, RN08, RN11, critério de aceite "RF25 — Salvar lista como template", fluxo F7, telas T03 e T05, não-objetivos da revisão 11/12 — `docs/refinamento.md`
- Especificação: ADR-03, ADR-04, §6 (formato do template), §7 (contratos), RT07–RT10, §17 (premissas) — `docs/especificacao.md`

## Justificativa da complexidade e do modelo
- **P:** uma fábrica pura, uma propriedade opcional num componente e uma ação nova numa view, tudo reaproveitando `promptText`, `showToast` e `putTemplate`.
- **sonnet:** toca três arquivos, um deles componente compartilhado (`actionSheet.js`) que não pode regredir nos outros menus; é o padrão para card de funcionalidade.

## Histórico
| Data | Skill | Status | Nota |
|---|---|---|---|
| 2026-12-11 | cards | → todo | criado a partir da revisão 11/12/2026 do refinamento e da especificacao v1 |
| 2026-12-11 | implement | todo → em_andamento | delegado a sonnet (subagente), modo direto na main, em paralelo com o CARD-027 |
