---
id: CARD-027
titulo: Botões − / + da quantidade e seleção ao tocar no editor de item
demanda: mvp
contexto: componentes
tipo: feature
camadas: [front]
complexidade: P
prioridade: mvp
incerteza: media
modelo_sugerido: sonnet
status: feito
requisitos: [RF24, RN20, RF12, RNF01, RNF06, RNF08, RT01, RT02, RT03, RT04, RT05, RT06, RT10]
telas: [T04]
depende_de: [CARD-005]
origem: [refinamento (revisão 11/12/2026), especificacao v1]
---

# CARD-027 — Botões − / + da quantidade e seleção ao tocar no editor de item

## Contexto
No uso assistido no mercado, itens com 2 ou 3 unidades obrigavam o usuário a apagar o "1" e digitar outro número no editor de item (T04). A revisão de 11/12/2026 do refinamento trouxe os botões − / + para itens em `un` (RF24) e a seleção automática do número ao tocar nos campos de quantidade e de valor (RN20). O editor é o mesmo para itens de lista e de template.

## Objetivo
No editor de item, mostrar "−" e "+" ao lado da quantidade quando a unidade é `un`, e fazer os campos de quantidade e de valor selecionarem o conteúdo ao receber o toque. "Salvar lista como template" é outro card (CARD-028).

## Detalhamento técnico
- **`src/calc.js`:** acrescentar a função pura (ADR-02 da spec):
  ```js
  /** RN20: adds delta (±1) keeping the decimal part, rounded to 3 places. null if the result is <= 0. */
  export function stepQuantity(value, delta)
  // stepQuantity(2.5, 1) -> 3.5 · stepQuantity(1, -1) -> null · stepQuantity(0.5, -1) -> null · stepQuantity(1.1, 1) -> 2.1
  ```
  Arredondar com `Math.round(x * 1000) / 1000`, para evitar o resíduo de ponto flutuante (`1.1 + 1 = 2.1000000000000005`).
- **`src/ui/itemEditor.js`** (único outro arquivo alterado):
  - **Layout (RT01):** o campo de quantidade passa a `[−] [campo] [+]` numa linha `flex gap-2`, com o campo em `flex-1 min-w-0`. Os botões são `type="button"`, usam `BTN_SECONDARY` de `src/ui/buttons.js` (que já garante 44 × 44 px) e têm `aria-label="Diminuir quantidade"` / `aria-label="Aumentar quantidade"`, com os textos visíveis "−" e "+". O `<label>` "Quantidade", o parágrafo de erro e o `aria-describedby` continuam como estão.
  - **Visibilidade (RT02):** os dois botões ficam visíveis só com a unidade `un`. No `change` dos rádios, que já atualiza o rótulo do valor, ligar ou desligar o atributo `hidden` dos botões. Ao abrir o editor de um item em `kg`, eles começam escondidos. A quantidade digitada não muda na troca de unidade.
  - **Toque (RT03, RT05):** ler o campo com `parseDecimal(quantityInput.value, { maxDecimals: 3 })`.
    - Se o valor for válido e maior que zero, aplicar `stepQuantity(valor, ±1)`.
    - No "+", com o campo vazio ou inválido, escrever `1`.
    - Escrever o resultado com vírgula decimal, como já é feito ao abrir o editor (`String(n).replace('.', ',')`).
    - Depois, fazer o mesmo que o evento `input` do campo já faz: `setError('quantity', null)` e `updateSubtotal()`.
  - **"−" desativado (RT04):** o "−" fica `disabled` quando o campo está vazio ou inválido, ou quando `stepQuantity(valor, -1)` é `null`. Recalcular ao abrir, a cada `input` do campo e depois de cada toque nos botões. Exemplos: com 1 ou 0,5 fica desativado; com 2 ou 1,5 fica ativo.
  - **Seleção ao tocar (RT06):** nos campos de quantidade e de valor, no evento `focus`, chamar `setTimeout(() => input.setSelectionRange(0, input.value.length), 0)`. Não usar `select()` direto no `focus`: no iOS não funciona de forma confiável, e sem o `setTimeout` o próprio toque desfaz a seleção. Vale também para o campo de valor quando ele abre com `autofocus` (`focus: 'price'`).
  - **Gravação:** os botões só mudam o campo. Nada é gravado até o "Salvar", e a validação do submit não muda.
  - O estado desativado do "−" precisa ser visível nos dois temas: se `BTN_SECONDARY` não tiver estilo de `disabled`, acrescentar no próprio botão as classes `disabled:opacity-50 disabled:cursor-not-allowed`, sempre como string completa (nunca montar classes dinamicamente).
- **CSS (RT10):** as classes novas exigem recompilar o `styles/output.css`: `./tailwindcss.exe -i styles/input.css -o styles/output.css --minify`.
- **Sem arquivo novo**, então o `APP_SHELL` do `sw.js` não muda. O IndexedDB também não muda.

## Critérios de aceite
- [x] Dado o editor aberto num item em `un` com quantidade 1, quando o usuário toca duas vezes em "+", então o campo mostra 3 e o subtotal acompanha (com valor R$ 5,00, mostra "Subtotal: R$ 15,00").
- [x] Com quantidade 1, o "−" aparece desativado. Com 0,5, também. Com 2, o "−" leva a 1 e então fica desativado.
- [x] Com 2,5, o "+" leva a 3,5 e o "−" leva a 1,5. Com 1,1, o "+" leva a 2,1, sem casas extras.
- [x] Ao trocar a unidade para `kg`, os botões somem e o campo continua aceitando digitação (ex.: 1,25). Ao voltar para `un`, eles reaparecem, e a quantidade digitada não muda na troca.
- [x] Um item que já está em `kg` abre o editor sem os botões.
- [x] Com o campo de quantidade apagado, o "+" escreve 1, e o "−" fica desativado enquanto o campo está vazio.
- [x] Mudar a quantidade pelos botões e fechar o painel sem salvar não altera o item. Tocar em "Salvar" grava a nova quantidade.
- [x] Ao tocar no campo de quantidade ou de valor, o número aparece todo selecionado: digitar "3" num campo com "1" deixa "3" (Android/Chrome; no iPhone, conferido no aparelho depois do deploy).
- [x] Os botões têm pelo menos 44 × 44 px e são anunciados pelo leitor de tela como "Diminuir quantidade" e "Aumentar quantidade" (o "−" desativado é anunciado como desativado).
- [x] Funciona igual no editor de item de lista e de template, nos temas claro e escuro.

## Como testar
**Validação manual (usuário)**
1. Abra o app pelo Live Server, com "Update on reload" marcado em DevTools › Application › Service Workers. Rode o Tailwind em `--watch` durante o desenvolvimento.
2. No console do DevTools, rode `const { stepQuantity } = await import('./src/calc.js');` e confira `stepQuantity(2.5, 1)` → `3.5`, `stepQuantity(1, -1)` → `null`, `stepQuantity(0.5, -1)` → `null` e `stepQuantity(1.1, 1)` → `2.1` (critérios 2 e 3).
3. Numa lista, abra um item com 1 un e valor R$ 5,00 e toque duas vezes em "+": confira 3 e "Subtotal: R$ 15,00" (critério 1).
4. Toque em "−" até 1 e confira o "−" desativado. Digite 0,5 e confira de novo. Digite 2,5, toque em "+" e depois em "−" duas vezes. Digite 1,1 e toque em "+" (critérios 2 e 3).
5. Troque a unidade para `kg` e de volta para `un`, e depois abra um item que já está em `kg` (critérios 4 e 5).
6. Apague o campo de quantidade e toque em "+" (critério 6).
7. Mude a quantidade pelos botões, feche o painel sem salvar e reabra o item. Repita, mas tocando em "Salvar" (critério 7).
8. Toque no campo de quantidade e digite "3". Toque no campo de valor e digite um número. Abra o editor pelo valor (tocar no preço na lista) e digite (critério 8). No celular Android, repita. No iPhone, confira depois do deploy.
9. Inspecione os botões no DevTools (tamanho e `aria-label`) e, se quiser, ligue o TalkBack (critério 9).
10. Repita o passo 3 no editor de um item de template, com o tema claro e com o escuro (critério 10).

**Testes automatizados**
Nenhum: o projeto não usa testes automatizados (CLAUDE.md, "No unit tests"). A função pura é conferida no console (passo 2).

## Observações
- RT05 (o "+" com campo vazio escreve 1) é premissa da spec: o refinamento não tratava esse caso.
- Tocar em "+" com o teclado aberto pode fechar o teclado, porque o campo perde o foco. Isso é aceito (spec §15).
- Se a seleção ao tocar falhar no iPhone, o ajuste vai num card futuro, depois da validação no aparelho. Os botões continuam resolvendo o caso de `un`.

## Pendências
- [CARD-005 — Editor de item (T04)](CARD-005-editor-de-item.md) (concluído)

## Fora do escopo
- Botões − / + direto na linha do item da lista (não-objetivo do refinamento).
- Botões − / + para `kg` ou com passo diferente de 1.
- Selecionar o texto ao tocar em outros campos (nome do item, adicionar rápido, prompts).
- "Salvar lista como template" (CARD-028).

## Referências
- Refinamento: RF24, RN20, critério de aceite "RF24 — Botões − / + da quantidade", tela T04, não-objetivos da revisão 11/12 — `docs/refinamento.md`
- Especificação: ADR-02, §7 (contrato de `stepQuantity`), RT01–RT06, RT10, §15 (riscos) — `docs/especificacao.md`
- `CLAUDE.md`: regras de iOS × Android, classes Tailwind completas, 44 px, `tabular-nums`

## Justificativa da complexidade e do modelo
- **P:** uma função pura e uma mudança localizada num componente existente.
- **sonnet:** há sutilezas (estado do "−", visibilidade por unidade, seleção ao tocar no iOS) que pedem mais cuidado que uma mudança mecânica.

## Implementação
- **Branch:** `main` (modo direto, conforme CLAUDE.md) · **Commit:** ver `CARD-027: botões − / + da quantidade e seleção ao tocar`
- **Modelo:** sonnet (subagente), em paralelo com o CARD-028 · **Modo:** direto (o subagente não commita; o orquestrador revisa e commita)
- **Decisões tomadas com o usuário antes de delegar:** Nenhuma

**Arquivos**
- `src/calc.js` — `stepQuantity(value, delta)`: soma, arredonda a 3 casas, `null` se ≤ 0
- `src/ui/itemEditor.js` — linha `[−] [campo] [+]`; visibilidade por unidade; "−" desativado (RT04); passo (RT03/RT05); seleção ao tocar nos campos de quantidade e de valor (RT06); constante local `STEP_BTN`
- `styles/output.css` — recompilado com `--minify` (`flex-1`, `min-w-0`, `disabled:` — junto com o CARD-028)

**Critérios de aceite**
| Critério | Como foi atendido |
|---|---|
| 1. Dois "+" a partir de 1 → 3, subtotal R$ 15,00 | `step(1)` escreve o campo e chama `updateSubtotal()` |
| 2. "−" desativado com 1 e 0,5; 2 → 1 e desativa | `updateMinus()` usa `stepQuantity(v, -1) !== null`; chamado ao abrir, no `input` e após cada toque |
| 3. 2,5 → 3,5 / 1,5; 1,1 → 2,1 | arredondamento `Math.round(x*1000)/1000` (ADR-02) |
| 4. `kg` esconde, `un` mostra, quantidade intacta | `change` dos rádios liga/desliga `hidden`; o campo não é tocado. O `[hidden]` do preflight usa `!important`, então vence o `inline-flex` do botão |
| 5. Item em `kg` abre sem botões | `hidden` no markup inicial conforme `item.unit` |
| 6. Campo vazio: "+" escreve 1, "−" desativado | ramo `delta > 0 ? 1 : null` em `step()`; `updateMinus()` com valor inválido → desativado |
| 7. Fechar sem salvar não altera; Salvar grava | botões só mudam o input; submit inalterado |
| 8. Seleção ao tocar | `focus` → `setTimeout(() => setSelectionRange(0, len), 0)` nos dois campos; o foco programático do `sheet.js` (`focus: 'price'`) também dispara. iPhone: validar no aparelho |
| 9. 44 × 44 px e `aria-label` | `BTN_SECONDARY` (`min-h-11 min-w-11`); "Diminuir/Aumentar quantidade"; `disabled` nativo |
| 10. Lista e template, dois temas | mesmo componente; só tokens semânticos |

**Testes:** nenhum automatizado (CLAUDE.md, "No unit tests"); exemplos do `stepQuantity` conferidos por raciocínio (2.5+1=3.5; 1−1=0→null; 0.5−1→null; 1.1+1→2.1). Validação manual pelo roteiro "Como testar" (passo 2 no console).
**Desvios do detalhamento:** `BTN_SECONDARY` não tinha estilo de `disabled`; as classes entraram numa constante local `STEP_BTN` no `itemEditor.js` (string completa), sem mexer em `buttons.js`.
**Perguntas em aberto:** Nenhuma
**Pontos de atenção para a revisão:** seleção ao tocar no iPhone só se confirma no aparelho depois do deploy; onda 12 vai no deploy com `APP_VERSION` 0.5.0 (não feito aqui).

### Rodada 2
- **V1 (layout):** o "−" passou para depois do campo; a linha ficou `[campo] [−] [+]`, com os dois botões lado a lado à direita. Desvio pedido pelo usuário em relação ao RT01 (`[−] [campo] [+]`). Feito direto na sessão principal (mudança de uma linha, só ordem do markup; sem classe nova, CSS não recompilado).
- **Commit:** ver `CARD-027: botões − / + lado a lado à direita do campo`

### Rodada 3
- **Origem:** Testes, rodada 2 (T2.1 bloqueante) e Revisão, rodada 1 (R1 sugestão) · **Modelo:** sonnet (mesmo subagente, retomado) · **Modo:** direto na `main`
- **T2.1 (foco ao abrir pelo preço):** corrigido em `src/ui/sheet.js:117`: o `[autofocus]` agora tem prioridade (`querySelector('[autofocus]') || querySelector('input, textarea, select') || querySelector('button')`, fallback `[data-sheet-close]` mantido). Só o `itemEditor.js` usa `autofocus` (Nome ou valor, conferido com grep), então os demais painéis abrem como antes e `focus: 'name'` não muda; com `focus: 'price'` o foco fica no valor e o listener de `focus` do card seleciona o conteúdo.
- **Desvio do detalhamento:** o card previa só `calc.js` e `itemEditor.js`; o `sheet.js` entrou por causa do T2.1, cuja causa é anterior ao card (CARD-004). Mudança de uma linha, autorizada pelo orquestrador.
- **R1 (sugestão):** não feito. Mover o foco para o campo de quantidade quando o "−" desativa abriria o teclado no uso por toque; fica para reavaliar se a validação com leitor de tela incomodar.
- **Commit:** ver `CARD-027: foco no valor ao abrir o editor pelo preço`
- **Testes:** nenhum automatizado (CLAUDE.md); conferência por leitura do diff. Repetir no navegador o passo 8 do Como testar (abrir pelo preço e digitar).

## Testes
### Rodada 1 — 2026-12-11 · passou (com lacunas)
- **Código testado:** `main` até `9ea0365` (o projeto trabalha direto na `main`, sem branch de card) · **Ambiente:** local, Windows; sem ferramenta de navegador disponível na sessão (nem Claude in Chrome nem o navegador embutido)
- **Suíte:** não há suíte automatizada (CLAUDE.md, "No unit tests", que prevalece sobre a skill). Build: `./tailwindcss.exe -i styles/input.css -o <scratchpad>/out.css --minify` gerou um arquivo idêntico (`cmp`) ao `styles/output.css` commitado, que já tem `flex-1`, `min-w-0`, `disabled:opacity-50` e `disabled:cursor-not-allowed`.
- **Testes escritos nesta etapa:** nenhum (CLAUDE.md proíbe arquivos, páginas e harnesses de teste). A lógica foi conferida por leitura do código, com os exemplos do card.

| Critério | Como foi verificado | Resultado |
|---|---|---|
| 1. Dois "+" a partir de 1 → 3; R$ 5,00 → "Subtotal: R$ 15,00" | leitura: `step(1)` → `stepQuantity(1,1)=2`, depois `3`; escreve `"3"` e chama `updateSubtotal()` (3 × 500 = 1500) | ✓ (código) |
| 2. "−" desativado com 1 e 0,5; 2 → 1 e desativa | leitura: `updateMinus()` chamado ao abrir, no `input` e após cada passo; `stepQuantity(1,-1)` e `(0.5,-1)` → `null` | ✓ (código) |
| 3. 2,5 → 3,5 / 1,5; 1,1 → 2,1 | leitura: `Math.round(2100.0000000000005)/1000 = 2.1`; `String(3.5).replace('.', ',')` → "3,5" | ✓ (código) |
| 4. `kg` esconde, `un` mostra, quantidade intacta | leitura: `change` dos rádios liga o `hidden`, sem tocar no campo; preflight `[hidden]{display:none!important}` no `output.css` vence o `inline-flex` | ✓ (código) |
| 5. Item em `kg` abre sem os botões | leitura: `hidden` no markup conforme `item.unit` | ✓ (código) |
| 6. Campo vazio: "+" escreve 1, "−" desativado | leitura: `parseDecimal('')` → `ok:false` → ramo `delta > 0 ? 1 : null`; `updateMinus()` → desativado | ✓ (código) |
| 7. Fechar sem salvar não altera; "Salvar" grava | leitura: os botões só mudam o `value` do campo; `close()` do painel não chama `onSave`; o submit não mudou | ✓ (código) |
| 8. Seleção ao tocar (quantidade e valor) | leitura: `focus` → `setTimeout(setSelectionRange(0, len), 0)` nos dois campos; os listeners são ligados em `render()`, antes do `showModal()`, então o `autofocus` do valor (`focus: 'price'`) também seleciona | não executado no navegador |
| 9. 44 × 44 px; "Diminuir/Aumentar quantidade"; "−" anunciado desativado | leitura: `BTN_SECONDARY` tem `min-h-11 min-w-11`; `aria-label` corretos; `disabled` nativo | ✓ (código); TalkBack não executado |
| 10. Igual em lista e template, temas claro e escuro | leitura: componente único (`openItemEditor`), só tokens semânticos; o desativado usa opacidade + atributo `disabled` | ✓ (código); visual não executado |

**Casos extras (leitura):** quantidade `0` → "+" escreve 1 e "−" desativado; quantidade com 4 casas (`1,2345`, inválida) → "+" troca por 1 (RT05: inválido → 1); campo `flex-1 min-w-0` encolhe ao lado dos botões em 375 px (o `w-full` do `FIELD` perde para o `flex-basis: 0%`); `APP_SHELL` e IndexedDB inalterados (nenhum arquivo novo) — ✓.
**Defeitos:** nenhum.
**Lacunas de verificação (para a revisão decidir):**
- Nenhum critério foi percorrido no navegador: a sessão não tinha ferramenta de navegador. O roteiro "Como testar" (passos 2 a 10) fica para o usuário, no Live Server e no Android.
- Critério 8 no iPhone: só no aparelho depois do deploy (já previsto no card e na spec §15).

### Rodada 2 — 2026-12-11 · ajustes
- **Motivo:** volta da validação (V1, layout) e pedido do usuário para testar de novo. A rodada 1 foi só leitura de código, por falta de navegador. Nesta, o app foi percorrido de verdade.
- **Código testado:** `main` até `32fb924` (`itemEditor.js` de `7fa8677`, com o ajuste do V1) · **Ambiente:** Live Server (`http://127.0.0.1:5500/`) + Chrome headless com perfil novo, viewport 375 × 812 mobile, toque emulado. A sessão continua sem Claude in Chrome, então o navegador foi dirigido pelo DevTools Protocol por um script PowerShell descartável (fora do repositório, sem arquivo de teste no projeto, conforme o CLAUDE.md). Toques reais (`Input.dispatchTouchEvent`) e digitação real (`Input.insertText`); dados semeados pelo `src/db.js` do próprio app.
- **Suíte:** não há suíte automatizada (CLAUDE.md). Roteiro no navegador: **41 verificações, 39 ok, 2 falhas** no código atual; as mesmas 2 falhas em 2 execuções anteriores, com o layout antigo.

**Resolução da rodada anterior e dos pontos de retorno:**
- Rodada 1 de testes: não tinha defeitos. A lacuna "nenhum critério percorrido no navegador" foi fechada, exceto o iPhone. A leitura de código da rodada 1 (e a da revisão) não pegou o T2.1, que só aparece rodando o app.
- **V1** (validação: botões lado a lado à direita do campo): **resolvido**. Ordem no DOM: campo, "−", "+". Os dois ficam à direita do campo, na mesma linha, com 8 px entre eles; em 375 px o campo fica com 237 px e o "+" termina em 359 px, sem estourar a tela.
- **R1** (revisão, sugestão): confirmado no navegador. Quando o "−" vai de 2 para 1, o foco vai para o `body`. Continua sendo sugestão, sem efeito no uso por toque.

| Critério | Como foi verificado (navegador) | Resultado |
|---|---|---|
| V1. Layout `[campo] [−] [+]` | posição e ordem medidas no editor aberto, 375 px | ✓ |
| 1. Dois "+" a partir de 1 → 3; "Subtotal: R$ 15,00" | item 1 un a R$ 5,00, dois toques no "+" | ✓ |
| 2. "−" desativado com 1 e 0,5; 2 → 1 e desativa | 3 → 2 (ativo) → 1 (desativado); toque no "−" desativado não muda; digitar 0,5 → desativado; digitar 2 → ativo | ✓ |
| 3. 2,5 → 3,5 / 1,5; 1,1 → 2,1 | digitar e tocar; 1,5 → 0,5 desativa | ✓ |
| 4. `kg` esconde, `un` mostra, quantidade intacta | toque no rótulo `kg`: botões com `display: none`, "Valor por kg", campo aceita 1,25; volta a `un`: botões visíveis, 1,25 intacto | ✓ |
| 5. Item em `kg` abre sem botões | item 1,25 kg: sem botões; trocar para `un` mostra (com "−" ativo) | ✓ |
| 6. Campo vazio: "+" escreve 1, "−" desativado | apagar com Backspace → "−" desativado; "+" → 1 | ✓ |
| 7. Fechar sem salvar não altera; "Salvar" grava | "Fechar" → banco continua 1, reabre com 1; "Salvar" → banco 3 e linha "Arroz 3 un" | ✓ |
| 8. Seleção ao tocar (quantidade e valor) | toque no campo de quantidade: selecionado (0..1), digitar 7 → "7"; toque no valor: "5,00" selecionado (0..4), digitar 6 → "6". **Abrir pelo preço da linha (`focus: 'price'`, exigido pelo Detalhamento/RT06 e pelo passo 8 do Como testar): falha, ver T2.1** | ✗ (T2.1) |
| 9. 44 × 44 px; rótulos; "−" anunciado desativado | medidas ≥ 44 px; `aria-label`/`type="button"`/texto "−" e "+"; árvore de acessibilidade do Chrome: `button "Diminuir quantidade"` com `disabled=true`, `button "Aumentar quantidade"` ativo; opacidade 0,5 | ✓ (TalkBack real não executado) |
| 10. Lista e template, temas claro e escuro | editor de item de template, com `cestinha.theme` = `light` e `dark`: "−" desativado em 1, dois "+" → 3 e R$ 15,00; cores do "+" seguem os tokens (claro: texto `rgb(26,31,28)` sobre `#fff`; escuro: `rgb(230,236,232)` sobre `rgb(24,32,28)`) | ✓ |

**Defeitos**

| ID | Severidade | Critério | Passos | Esperado × obtido | Evidência |
|---|---|---|---|---|---|
| T2.1 | bloqueante (causa anterior ao card) | 8 / RT06, na parte "vale também para o campo de valor quando ele abre com `autofocus` (`focus: 'price'`)"; passo 8 do Como testar | 1. Lista com "Arroz", 3 un, R$ 5,00. 2. Tocar no preço da linha ("R$ 5,00/un"). 3. Digitar "4". | **Esperado:** o editor abre com o foco no valor e "5,00" selecionado; digitar deixa "4". **Obtido:** o valor recebe o foco e é selecionado, mas logo depois o foco vai para o campo **Nome**. O "4" não vai para o valor, que continua "5,00". Reproduzido 3 vezes, também abrindo com `click()` sem toque. | [`evidencias/CARD-027/T2.1-foco-ao-abrir-pelo-preco.txt`](../evidencias/CARD-027/T2.1-foco-ao-abrir-pelo-preco.txt) |

**Causa (para a `implement`):** `src/ui/sheet.js:117`, `bodyEl.querySelector('[autofocus], input, textarea, select')`. Com uma lista de seletores, o `querySelector` devolve o primeiro elemento **em ordem no documento** que casa com qualquer um deles. Como o Nome vem antes do valor, ele sempre vence o `[autofocus]`. O código do CARD-027 está certo: o listener de `focus` seleciona o valor. O problema é o `openSheet`, que tira o foco logo depois. A linha vem do CARD-004 (`7921c32`, 08/11), então tocar no preço nunca deixou o foco no valor (afeta também o RF11 do CARD-010). A correção natural é priorizar o `[autofocus]` (ex.: `bodyEl.querySelector('[autofocus]') || bodyEl.querySelector('input, textarea, select') || …`). Ela fica fora do "único outro arquivo alterado" do Detalhamento: registrar o desvio na Implementação, ou o usuário decide levar o T2.1 para um card próprio.

**Casos extras:** quantidade 0 e 4 casas (rodada 1, leitura) — sem mudança; nenhum outro comportamento do editor regrediu nos roteiros dos dois cards (salvar item de lista e de template pelo editor, 4 vezes, no roteiro do CARD-028; os dois roteiros completos estão na rodada 2 de cada card) — ✓.
**Lacunas de verificação:** iPhone (seleção ao tocar e o T2.1), só no aparelho depois do deploy. Android real e TalkBack real: o roteiro usou a emulação mobile do Chrome desktop.

### Rodada 3 — 2026-12-11 · passou
- **Código testado:** `main` até `087ea68` (`sheet.js` de `584db44`, correção do T2.1; `itemEditor.js` de `7fa8677`) · **Ambiente:** o Live Server tinha parado, então servi o repositório por um servidor estático só de leitura (PowerShell `HttpListener` em `http://localhost:5501/`, descartável, fora do repositório) + Chrome headless com perfil novo, 375 × 812 mobile, toque emulado, dirigido pelo DevTools Protocol (os mesmos roteiros da rodada 2, também fora do repositório)
- **Suíte:** não há suíte automatizada (CLAUDE.md). Roteiro do CARD-027: **45 verificações, 45 ok** (as 41 da rodada 2 + 4 de foco inicial). Roteiro do CARD-028, rodado de novo como regressão do `sheet.js` (menus, prompts, falha simulada, painel Nova lista): **30 verificações, 30 ok**.
- **CSS:** a rodada 3 não criou classes; o `styles/output.css` não muda.

**Resolução da rodada anterior**
| Defeito | Resolvido? | Como foi conferido |
|---|---|---|
| T2.1 (abrir pelo preço deixava o foco no Nome) | **sim** | tocar no preço da linha: o valor fica focado e "5,00" selecionado (0..4); digitar "4" deixa "4", e o Nome continua "Arroz"; repetido numa segunda abertura |

**Regressão do `sheet.js` (foco inicial de todos os painéis):** só o `itemEditor.js` usa `autofocus` (grep em `src/`), então nos outros painéis o elemento focado é, por construção, o mesmo de antes. No navegador: abrir pelo nome → foco no Nome; menu "⋮" da lista → foco em "Renomear"; prompt "Salvar como template" → campo focado e selecionado; painel Nova lista, menus de ordenação e de template, aviso de falha → iguais à rodada 2 — ✓.

| Critério | Resultado nesta rodada |
|---|---|
| V1. Layout `[campo] [−] [+]` | ✓ (campo 237 px, 8 px entre os botões, "+" termina em 359 px de 375) |
| 1 · 2 · 3 · 4 · 5 · 6 · 7 | ✓ (mesmos passos da rodada 2) |
| 8. Seleção ao tocar, inclusive abrindo pelo preço | ✓ (T2.1 resolvido) |
| 9. 44 × 44 px, rótulos, "−" desativado na árvore de acessibilidade | ✓ (TalkBack real não executado) |
| 10. Lista e template, temas claro e escuro | ✓ |

**Defeitos:** nenhum.
**R1 (sugestão da revisão):** continua do mesmo jeito (foco vai para o `body` quando o "−" desativa). A implementação explicou por que não mexeu nisso; fica para a revisão e a validação com leitor de tela.
**Lacunas de verificação:** iPhone (seleção ao tocar e foco ao abrir pelo preço) só no aparelho depois do deploy; Android real e TalkBack real (o roteiro usou a emulação mobile do Chrome desktop).

## Revisão
### Rodada 1 — 2026-12-11 · aprovado
- **Diff revisado:** `9ea0365` (`CARD-027: botões − / + da quantidade e seleção ao tocar`, modo direto na `main`) · **Revisor:** sessão separada
- **Testes e lint:** não há suíte nem lint (CLAUDE.md, "No unit tests"); `styles/output.css` commitado já contém `flex-1`, `min-w-0`, `disabled:opacity-50`, `disabled:cursor-not-allowed` e o preflight `[hidden]{display:none!important}` (bate com a seção Testes)
- **Verificação do QA:** 10/10 critérios conferidos por leitura do código; nenhum percorrido no navegador (sessão sem ferramenta de navegador). Conferi de novo por leitura: `stepQuantity` com os quatro exemplos do card, `step()`/`updateMinus()` nos casos vazio, 0, 1, 0,5, 2, 2,5 e 1,1, visibilidade por unidade e listeners ligados antes do `showModal()` (o `autofocus` do valor também seleciona). Sem prova em execução: todos os critérios, em especial 8 (seleção ao tocar; iPhone só no aparelho) e 9 (TalkBack), que ficam para a Validação manual

| ID | Severidade | Onde | Problema | Correção sugerida |
|---|---|---|---|---|
| R1 | sugestão | `src/ui/itemEditor.js:126` | Ao tocar "−" de 2 para 1, o próprio botão focado vira `disabled` e o foco vai para o `body` do diálogo; com TalkBack/teclado o usuário perde a posição. Não afeta o uso por toque. | Se a validação com leitor de tela incomodar, mover o foco para o campo de quantidade quando o "−" ficar desativado tendo o foco. |

**Critérios de aceite:** 1 ✓ · 2 ✓ · 3 ✓ · 4 ✓ · 5 ✓ · 6 ✓ · 7 ✓ · 8 ✓ (código; Android e iPhone na validação) · 9 ✓ (código; TalkBack na validação) · 10 ✓ (código) — todos por leitura, sem execução no navegador
**Merge:** modo direto (CLAUDE.md: só `main`); o código já está na `main` desde `9ea0365`, nada a mesclar
**Pontos positivos:** `stepQuantity` pura no `calc.js` e o "−" recalculado nos três pontos certos (abrir, `input`, passo)

### Rodada 2 — 2026-12-11 · aprovado
- **Diff revisado:** `22de377..4350ec7` (código: `7fa8677` V1 e `584db44` T2.1, modo direto na `main`) · **Revisor:** sessão separada
- **Testes e lint:** não há suíte nem lint (CLAUDE.md); nenhuma classe nova, `styles/output.css` inalterado (bate com a seção Testes)
- **Verificação do QA:** rodada 3 no navegador (Chrome headless, 375 px, toque emulado): 45/45 do roteiro do CARD-027 e 30/30 do CARD-028 como regressão do `sheet.js`. Fecha a lacuna da rodada 1 (critérios só por leitura). Seguem sem prova: iPhone (seleção ao tocar e foco ao abrir pelo preço) e Android/TalkBack reais, já previstos para a validação

**Resolução da rodada anterior e da validação**
| ID | Resolvido | Observação |
|---|---|---|
| V1 (validação) | sim | markup `[campo] [−] [+]` (`itemEditor.js:48-51`), só a ordem mudou; medido no navegador pela `test` |
| R1 (sugestão) | não feito | aceito: mover o foco para o campo abriria o teclado no toque; reavaliar só se o leitor de tela incomodar |
| T2.1 (testes, rodada 2) | sim | `sheet.js:117` prioriza `[autofocus]`; só o `itemEditor.js` usa `autofocus` (grep em `src/`), e só um campo por vez (`nameAuto`/`priceAuto`), então os outros painéis focam o mesmo elemento de antes. Desvio do "único outro arquivo" registrado e justificado (causa do CARD-004) |

| ID | Severidade | Onde | Problema | Correção sugerida |
|---|---|---|---|---|
| R2.1 | sugestão | `docs/especificacao.md` (RT01) | O RT01 ainda descreve `[−] [campo] [+]`; o código segue o V1 (`[campo] [−] [+]`). Um agente futuro que leia só a spec pode "corrigir" o layout de volta. | Atualizar o RT01 para o layout validado pelo usuário (skill `spec`, ou uma linha à mão). |

**Critérios de aceite:** 1 ✓ · 2 ✓ · 3 ✓ · 4 ✓ · 5 ✓ · 6 ✓ · 7 ✓ · 8 ✓ (iPhone no aparelho) · 9 ✓ (TalkBack real na validação) · 10 ✓
**Merge:** modo direto; o código já está na `main` desde `584db44`, nada a mesclar

## Validação
- **V1** — Critério 1 / RT01 (layout). Passos: abrir o editor de um item em `un` (tema escuro). Esperado (pedido do usuário): "gostaria que os dois botões ficassem lado a lado na direita do campo". Obtido: os botões ficavam nas extremidades, "−" à esquerda e "+" à direita do campo.
- **Rodada 2 — 2026-12-11 · aprovado:** o usuário validou o card depois dos ajustes (V1 e T2.1); 10/10 critérios marcados. O critério 8 no iPhone é conferido no aparelho depois do deploy; se falhar, o ajuste vai num card novo (Observações do card).

## Histórico
| Data | Skill | Status | Nota |
|---|---|---|---|
| 2026-12-11 | cards | → todo | criado a partir da revisão 11/12/2026 do refinamento e da especificacao v1 |
| 2026-12-11 | implement | todo → em_andamento | delegado a sonnet (subagente), modo direto na main, em paralelo com o CARD-028 |
| 2026-12-11 | implement | em_andamento → em_teste | diff revisado contra os critérios, CSS recompilado; sem testes automatizados (CLAUDE.md) |
| 2026-12-11 | test | em_teste → em_revisao | rodada 1: 10/10 critérios conferidos por leitura do código, CSS confere; sem navegador na sessão (lacuna para a revisão) |
| 2026-12-11 | review | em_revisao → validacao | rodada 1: aprovado, 1 sugestão; critérios só por leitura (validação manual); código já na main (modo direto) |
| 2026-12-11 | usuario | validacao → ajustes | V1: botões − / + lado a lado à direita do campo |
| 2026-12-11 | implement | ajustes → em_teste | rodada 2: "−" movido para depois do campo, direto na main (sem branch nova: modo direto) |
| 2026-12-11 | test | em_teste → ajustes | rodada 2, no navegador (Chrome headless, 375 px, toque emulado): 39/41 ok; V1 resolvido; T2.1 bloqueante: abrir pelo preço deixa o foco no Nome (sheet.js:117, anterior ao card) |
| 2026-12-11 | implement | ajustes → em_andamento | rodada 3: T2.1 (foco ao abrir pelo preço, `sheet.js`); R1 não feito (sugestão; mover o foco para o campo abriria o teclado no toque). Retomado o subagente sonnet |
| 2026-12-11 | implement | em_andamento → em_teste | rodada 3: T2.1 corrigido em `sheet.js` (1 linha, desvio registrado); R1 não feito |
| 2026-12-11 | test | em_teste → em_revisao | rodada 3, no navegador (Chrome headless, 375 px, toque emulado): 45/45 ok, T2.1 resolvido; regressão do sheet.js pelo roteiro do CARD-028: 30/30 ok |
| 2026-12-11 | review | em_revisao → validacao | rodada 2: V1 e T2.1 resolvidos, R1 aceito sem mudança, 1 sugestão (RT01 da spec desatualizado); código já na main |
| 2026-12-11 | usuario | validacao → feito | validado pelo usuário; iPhone (critério 8) conferido depois do deploy |
