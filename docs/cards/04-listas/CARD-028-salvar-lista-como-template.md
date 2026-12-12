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
status: feito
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
- [x] O menu "⋮" da lista mostra, nesta ordem: Renomear, Salvar como template, Excluir lista.
- [x] Numa lista sem itens, "Salvar como template" aparece desativado (esmaecido e sem efeito ao tocar). Os outros menus do app (ordenação das listas, menu do template) continuam iguais.
- [x] Dado a lista "11/12/2026" com 12 itens (8 marcados, 10 com valor), quando o usuário escolhe "Salvar como template", então abre o painel "Salvar como template" com o campo "Nome do template" preenchido com "11/12/2026" e o botão "Criar template".
- [x] Ao confirmar, aparece o aviso "Template '11/12/2026' criado." e o usuário continua na lista, que segue igual: mesmos itens, marcações e nome.
- [x] Na aba Templates, o template novo aparece no topo com 12 itens. Ao abri-lo, cada item tem o mesmo nome, quantidade, unidade e valor da lista, os sem valor continuam sem valor, nenhum aparece marcado, e a ordem é a de inserção na lista.
- [x] Editar um item do template novo não muda a lista, e editar a lista não muda o template (RN08).
- [x] Com o nome editado para "Feira do mês", o template é criado com esse nome. Com o nome apagado, aparece "Informe um nome." e nada é criado. Cancelar o painel não cria nada.
- [x] Um nome igual ao de um template existente é aceito (dois templates com o mesmo nome).
- [x] Se a gravação falhar, aparece "Não foi possível criar o template." e a lista não muda.
- [x] Gerar uma lista nova a partir do template criado (Nova lista) traz os 12 itens desmarcados.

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

## Implementação
- **Branch:** `main` (modo direto, conforme CLAUDE.md) · **Commit:** ver `CARD-028: salvar lista como template`
- **Modelo:** sonnet (subagente), em paralelo com o CARD-027 · **Modo:** direto (o subagente não commita; o orquestrador revisa e commita)
- **Decisões tomadas com o usuário antes de delegar:** Nenhuma

**Arquivos**
- `src/model.js` — `templateFromList(list, name)` sobre `createTemplate`; itens com `id` novo, sem `checked`, mesmo `order`
- `src/ui/actionSheet.js` — propriedade opcional `disabled` (atributo `disabled` + `disabled:opacity-50 disabled:cursor-not-allowed`); o clique ignora ação desativada. Sem `disabled`, markup idêntico ao anterior
- `src/views/list.js` — menu "⋮": Renomear, Salvar como template (`disabled: list.items.length === 0`), Excluir lista; `saveAsTemplate()` com a trava `busy`
- `styles/output.css` — recompilado com `--minify` (classes `disabled:`)

**Critérios de aceite**
| Critério | Como foi atendido |
|---|---|
| 1. Ordem do menu | array de ações em `views/list.js` nessa ordem |
| 2. Desativado na lista vazia; outros menus iguais | `disabled` só quando passado; chamadores antigos não passam |
| 3. Painel com nome da lista e "Criar template" | `promptText({ title, label: 'Nome do template', value: list.name, confirmLabel: 'Criar template' })` |
| 4. Aviso e lista intacta | `showToast` "Template '…' criado."; sem `save()`/`persist()` |
| 5. Template no topo com todos os itens, sem marcação, ordem de inserção | fábrica copia todos os itens; `getAllTemplates` ordena por `updatedAt` |
| 6. Independência (RN08) | ids novos, campos primitivos copiados por valor |
| 7. Nome editado / vazio / cancelar | validação do `promptText`; `null` → retorna sem gravar |
| 8. Nome repetido aceito | sem checagem de unicidade |
| 9. Falha na gravação | `try/catch` no `putTemplate` → "Não foi possível criar o template." |
| 10. Nova lista do template vem desmarcada | `listFromTemplate` já gera `checked: false` |

**Testes:** nenhum automatizado (CLAUDE.md, "No unit tests"); conferência por leitura do diff contra os critérios. Validação manual pelo roteiro "Como testar".
**Desvios do detalhamento:** Nenhum
**Perguntas em aberto:** Nenhuma
**Pontos de atenção para a revisão:** o `try/catch` cobre só o `putTemplate` (mesmo padrão das outras ações); o toast usa o nome já aparado pelo `promptText`.

## Testes
### Rodada 1 — 2026-12-11 · passou (com lacunas)
- **Código testado:** `main` até `658cfae` (o projeto trabalha direto na `main`, sem branch de card) · **Ambiente:** local, Windows; sem ferramenta de navegador disponível na sessão (nem Claude in Chrome nem o navegador embutido)
- **Suíte:** não há suíte automatizada (CLAUDE.md, "No unit tests", que prevalece sobre a skill). Build: o `styles/output.css` commitado é idêntico ao recompilado com `--minify` e tem `disabled:opacity-50` e `disabled:cursor-not-allowed`.
- **Testes escritos nesta etapa:** nenhum (CLAUDE.md proíbe arquivos, páginas e harnesses de teste). A lógica foi conferida por leitura do código, com os exemplos do card.

| Critério | Como foi verificado | Resultado |
|---|---|---|
| 1. Ordem do menu: Renomear, Salvar como template, Excluir lista | leitura: array de ações em `views/list.js` | ✓ (código) |
| 2. Desativado na lista vazia; outros menus iguais | leitura: `disabled: list.items.length === 0` avaliado a cada abertura do menu; atributo `disabled` + guarda no clique (o painel não fecha); sem `disabled`, o markup do botão é idêntico ao anterior (ordenação e menu do template intactos) | ✓ (código) |
| 3. Painel "Salvar como template", "Nome do template" = nome da lista, botão "Criar template" | leitura: argumentos do `promptText` | ✓ (código) |
| 4. Aviso "Template '11/12/2026' criado." e lista intacta | leitura: `showToast` com o nome aparado; nenhuma chamada a `save()`/`persist()`/`putList`, e `templateFromList` só lê a lista | ✓ (código) |
| 5. Template no topo, 12 itens, mesmos campos, sem marcação, ordem de inserção | leitura: copia todos os itens (marcados ou não) sem `checked`, com o mesmo `order`; `putTemplate` → `updatedAt` mais novo → topo; `views/template.js` ordena por `order` | ✓ (código) |
| 6. Independência (RN08) | leitura: `id` novo por item, campos primitivos copiados por valor | ✓ (código) |
| 7. Nome editado / vazio / cancelar | leitura: `promptText` valida o vazio ("Informe um nome.") e devolve `null` ao cancelar → `return` sem gravar; `busy` volta a `false` no `finally` | ✓ (código) |
| 8. Nome repetido aceito | leitura: sem checagem de unicidade | ✓ (código) |
| 9. Falha na gravação → "Não foi possível criar o template." | leitura: `try/catch` só em volta do `putTemplate`; a lista não é tocada | ✓ (código); falha simulada não executada |
| 10. Nova lista do template vem com os itens desmarcados | leitura: `listFromTemplate` define `checked: false` | ✓ (código) |

**Casos extras (leitura):** duplo toque (trava `busy`, compartilhada com renomear/excluir); nome com `<`/`'` (o aviso usa `textContent` e o card do template usa `html` com escape); `order` com buracos preservado (observação do card) — ✓.
**Defeitos:** nenhum.
**Lacunas de verificação (para a revisão decidir):**
- Nenhum critério foi percorrido no navegador: a sessão não tinha ferramenta de navegador. O roteiro "Como testar" (passos 2 a 11, incluindo a falha simulada com breakpoint no passo 10) fica para o usuário, no Live Server e no Android.

### Rodada 2 — 2026-12-11 · passou (informativa: o card já estava em `validacao`, status não muda)
- **Motivo:** o usuário pediu para testar a onda de novo. A rodada 1 (e a revisão) foram só leitura de código. Esta rodada percorre o app de verdade e serve de apoio à Validação do usuário. O card já tinha sido aprovado na revisão, então o status continua `validacao`.
- **Código testado:** `main` até `32fb924` (o código do card não mudou desde `658cfae`) · **Ambiente:** Live Server (`http://127.0.0.1:5500/`) + Chrome headless com perfil novo, viewport 375 × 812 mobile, toque emulado, dirigido pelo DevTools Protocol por um script PowerShell descartável (fora do repositório, sem arquivo de teste no projeto, conforme o CLAUDE.md). Toques e digitação reais; dados semeados pelo `src/db.js` do próprio app.
- **Suíte:** não há suíte automatizada (CLAUDE.md). Roteiro no navegador: **30 verificações, 30 ok**.

**Resolução da rodada anterior:** a rodada 1 não tinha defeitos. A lacuna "nenhum critério percorrido no navegador" foi fechada.

Dados: a lista "11/12/2026" com 12 itens (8 marcados, 10 com valor, 4 em `kg`), `order` com buracos e inserida fora da ordem exibida; mais a lista "Vazia" e o template "Base".

| Critério | Como foi verificado (navegador) | Resultado |
|---|---|---|
| 1. Ordem do menu | menu "⋮": Renomear · Salvar como template · Excluir lista, todos ativos | ✓ |
| 2. Desativado na lista vazia; outros menus iguais | lista "Vazia": `disabled`, opacidade 0,5; tocar nele não fecha o menu nem abre o painel. Menu de ordenação (✓Mais recentes · Mais antigas · Alteradas por último · Nome A–Z) e menu do template (Renomear · Excluir template) sem nenhum botão `disabled` nem classe `disabled:` | ✓ |
| 3. Painel e nome sugerido | título "Salvar como template", rótulo "Nome do template", valor "11/12/2026" (focado e selecionado), botão "Criar template" | ✓ |
| 4. Aviso e lista intacta | aviso "Template '11/12/2026' criado." visível; continua em `#/list/…` sem painel aberto; o registro da lista no banco é idêntico ao de antes, inclusive o `updatedAt`; tela com 12 itens, 8 marcados | ✓ |
| 5. Template no topo, cópia fiel, ordem de inserção | `getAllTemplates()[0]`: 12 itens com nome, quantidade, unidade, valor e `order` iguais, 2 sem valor, 4 em `kg`, nenhum com `checked`, todos com `id` novo, registro só com `createdAt,id,items,name,updatedAt`. Aba Templates: "11/12/2026 · 12 itens" no topo. Detalhe na ordem de inserção (Arroz … Água) | ✓ |
| 6. Independência (RN08) | pelo editor: Arroz 2 → 3 no template (a lista no banco não muda); Leite 6 → 7 na lista (o template no banco não muda) | ✓ |
| 7. Nome editado / vazio / cancelar | "Feira do mês" criado, com aviso; nome apagado: "Informe um nome.", `aria-invalid`, painel aberto, nada criado; "Fechar": nada criado; voltar do Android (`history.back()`) com o painel aberto: fecha, nada criado, continua na lista | ✓ |
| 8. Nome repetido | "Base" de novo → dois templates "Base" | ✓ |
| 9. Falha na gravação | `IDBObjectStore.prototype.put` forçado a lançar `QuotaExceededError` só no store `templates`: aviso "Não foi possível criar o template.", nenhum template criado, lista intacta; depois de restaurar, nova tentativa funciona (a trava `busy` foi liberada) | ✓ |
| 10. Nova lista do template | Listas › "+" › escolher o template novo › Criar: abre a lista nova com `templateId` do template, 12 itens, todos `checked: false`, nenhum marcado na tela | ✓ |

**Defeitos:** nenhum.
**Lacunas de verificação:** Android e iPhone reais (o roteiro usou a emulação mobile do Chrome desktop); conferir no aparelho depois do deploy.

## Revisão
### Rodada 1 — 2026-12-11 · aprovado
- **Diff revisado:** `658cfae` (`CARD-028: salvar lista como template`, modo direto na `main`) · **Revisor:** sessão separada
- **Testes e lint:** não há suíte nem lint (CLAUDE.md, "No unit tests"); `styles/output.css` commitado contém as classes `disabled:` (bate com a seção Testes)
- **Verificação do QA:** 10/10 critérios conferidos por leitura do código; nenhum percorrido no navegador (sessão sem ferramenta de navegador), e a falha simulada (critério 9) não foi executada. Conferi de novo por leitura: `templateFromList` (todos os itens, `id` novo, sem `checked`, `order` original, sem vínculo com a lista), `disabled` avaliado a cada abertura do menu, guarda no clique do `actionSheet` (chamadores sem `disabled` geram o mesmo markup de antes), `promptText` com `confirmLabel` e nome aparado, trava `busy` e nenhuma gravação da lista. Sem prova em execução: todos os critérios, que ficam para a Validação manual

Nenhum achado.

**Critérios de aceite:** 1 ✓ · 2 ✓ · 3 ✓ · 4 ✓ · 5 ✓ · 6 ✓ · 7 ✓ · 8 ✓ · 9 ✓ (código; falha simulada na validação) · 10 ✓ — todos por leitura, sem execução no navegador
**Merge:** modo direto (CLAUDE.md: só `main`); o código já está na `main` desde `658cfae`, nada a mesclar
**Pontos positivos:** `disabled` no `actionSheet` entrou sem mudar o markup dos menus existentes

## Validação
- **Rodada 1 — 2026-12-11 · aprovado:** o usuário validou o card; 10/10 critérios marcados, sem problemas.

## Histórico
| Data | Skill | Status | Nota |
|---|---|---|---|
| 2026-12-11 | cards | → todo | criado a partir da revisão 11/12/2026 do refinamento e da especificacao v1 |
| 2026-12-11 | implement | todo → em_andamento | delegado a sonnet (subagente), modo direto na main, em paralelo com o CARD-027 |
| 2026-12-11 | implement | em_andamento → em_teste | diff revisado contra os critérios, CSS recompilado; sem testes automatizados (CLAUDE.md) |
| 2026-12-11 | test | em_teste → em_revisao | rodada 1: 10/10 critérios conferidos por leitura do código, CSS confere; sem navegador na sessão (lacuna para a revisão) |
| 2026-12-11 | review | em_revisao → validacao | rodada 1: aprovado, sem achados; critérios só por leitura (validação manual); código já na main (modo direto) |
| 2026-12-11 | test | validacao (sem mudança) | rodada 2 informativa, a pedido do usuário, no navegador (Chrome headless, 375 px, toque emulado): 30/30 ok, sem defeitos |
| 2026-12-11 | usuario | validacao → feito | validado pelo usuário |
