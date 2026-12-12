---
documento: especificacao
projeto: Cestinha
demanda: mvp
status: concluido
versao: 1
atualizado_em: 2026-12-11
pendencias_abertas: 0
baseado_em: [refinamento (revisão 11/12/2026)]
proximo_passo: cards
---

# Especificação técnica — Cestinha

> **Escopo deste documento:** o sistema já existe e está publicado (versão 0.3.0). As decisões de base (stack, arquitetura, dados, deploy) já estão registradas em outros arquivos e **não são repetidas aqui** (ver §2). Este documento especifica as mudanças a partir da revisão de 11/12/2026 do refinamento: **RF24/RN20** (botões − / + da quantidade e seleção ao tocar) e **RF25/RN21** (salvar lista como template). Revisões futuras acrescentam seções e sobem a versão.

## 1. Resumo técnico
É um PWA offline de um único usuário, feito em JavaScript vanilla com módulos ES e servido como arquivos estáticos no GitHub Pages. Os dados ficam no IndexedDB nativo e o estilo vem do Tailwind v4 (CLI standalone). A revisão de 11/12 é só de front-end: não muda o banco, não cria arquivo nem dependência nova e não chama a rede.

## 2. Sistema existente
A fonte da verdade para o que já existe é:

| Assunto | Onde está |
|---|---|
| Stack, restrições (sem framework, sem npm, sem CDN), comandos, regras de domínio, regra de "sem testes" | [`CLAUDE.md`](../CLAUDE.md) |
| Stack com justificativas e alternativas | [refinamento §7](refinamento.md#7-stack-definida) |
| Modelo de dados (stores `templates` e `lists`, itens embutidos, `localStorage`, arquivo de backup) | [refinamento §11](refinamento.md#11-modelo-de-dados) |
| Arquitetura e pontos de atenção técnicos | [refinamento §12](refinamento.md#12-arquitetura-e-pontos-de-atenção) |
| Deploy e checklist | [`docs/deploy.md`](deploy.md) |

Componentes que esta revisão toca, todos já existentes:

| Arquivo | Papel hoje |
|---|---|
| `src/calc.js` | Funções puras: totais, formatação e parsing pt-BR (`parseDecimal`, `formatQuantity`…) |
| `src/model.js` | Fábricas puras de registros (`createTemplate`, `listFromTemplate`…) |
| `src/ui/itemEditor.js` | Painel do editor de item (T04), compartilhado por lista e template |
| `src/ui/actionSheet.js` | Menu de ações em painel inferior (`openActionSheet`) |
| `src/ui/prompt.js` | `promptText`: pede um nome obrigatório, com o texto já selecionado |
| `src/ui/toast.js` | `showToast`: aviso não bloqueante |
| `src/views/list.js` | Detalhe da lista (T03), com o menu "⋮" (Renomear, Excluir lista) |
| `src/db.js` | Único módulo que acessa o IndexedDB (`putTemplate`) |

## 3. Arquitetura da revisão
```mermaid
flowchart LR
  subgraph RF24
    E[itemEditor.js] -->|stepQuantity| C[calc.js]
  end
  subgraph RF25
    L[views/list.js] -->|menu| A[actionSheet.js]
    L -->|nome| P[prompt.js]
    L -->|templateFromList| M[model.js]
    L -->|putTemplate| D[db.js] --> IDB[(IndexedDB · templates)]
    L -->|aviso| T[toast.js]
  end
```
As regras ficam nas funções puras (`calc.js`, `model.js`), e as views e componentes só orquestram. Tudo é síncrono, exceto a gravação no IndexedDB, que já é assíncrona.

## 4. Stack
Não muda (ver §2).

## 5. Decisões de arquitetura

### ADR-01 — Spec enxuta, apontando para os documentos existentes
- **Status:** aceito
- **Contexto:** o projeto foi construído antes de existir uma `especificacao.md`. As decisões técnicas estão no CLAUDE.md e nas seções 7, 11 e 12 do refinamento.
- **Decisão:** a spec referencia esses documentos em vez de copiar o que eles dizem, e detalha só as revisões novas.
- **Alternativas:** consolidar tudo numa spec completa. Foi descartada porque duplica conteúdo, e as duas cópias se dessincronizariam.
- **Consequências:** quem implementa lê o CLAUDE.md, que já é carregado automaticamente, mais esta spec. Mudanças na base continuam indo para o CLAUDE.md e para o refinamento.
- **Origem:** usuário

### ADR-02 — Passo da quantidade numa função pura com arredondamento
- **Status:** aceito
- **Contexto:** RN20 manda somar ou subtrair 1 mantendo a parte decimal, com até 3 casas. Em ponto flutuante, `1.1 + 1` dá `2.1000000000000005`.
- **Decisão:** `stepQuantity(value, delta)` em `calc.js` arredonda o resultado para 3 casas (`Math.round(x * 1000) / 1000`) e devolve `null` quando o resultado seria ≤ 0. O editor usa o `null` para desativar o "−".
- **Alternativas:** conta direta no editor, que espalharia a regra e o bug de ponto flutuante; trabalhar em milésimos inteiros, que muda a representação sem necessidade.
- **Consequências:** a regra fica testável no console, como as outras de `calc.js`.
- **Origem:** recomendação

### ADR-03 — Lista → template como fábrica pura, espelhando `listFromTemplate`
- **Status:** aceito
- **Contexto:** RF25/RN21 pedem cópia independente dos itens (identidade nova, sem marcação, mesma ordem de inserção) e nenhum vínculo com a lista.
- **Decisão:** `templateFromList(list, name)` em `model.js`, montado sobre `createTemplate(name)`. Os itens copiam `name`, `quantity`, `unit`, `priceCents` e `order`, ganham `id` novo e **não** levam `checked`.
- **Alternativas:** montar o registro dentro da view, o que quebraria o padrão de fábricas puras.
- **Consequências:** o template não guarda a origem (não existe campo `listId`), e o schema não muda.
- **Origem:** recomendação

### ADR-04 — Opção desativada no `openActionSheet`
- **Status:** aceito
- **Contexto:** "Salvar como template" fica desativado com a lista vazia (RN21, T03). Hoje o `openActionSheet` não tem opção desativada.
- **Decisão:** acrescentar a propriedade opcional `disabled` à ação. O botão é renderizado com o atributo `disabled` (o navegador não dispara clique), opacidade reduzida e `cursor-not-allowed`. Os chamadores atuais não mudam.
- **Alternativas:** esconder a opção com a lista vazia. Foi descartada porque o refinamento pede "desativado", e a opção visível ensina que o recurso existe.
- **Consequências:** o estado desativado não depende só de cor, porque vem do atributo `disabled`, anunciado por leitor de tela, e da opacidade (RNF08).
- **Origem:** recomendação

## 6. Modelo de dados
**Sem mudança.** Não há versão nova do IndexedDB, campo ou índice novo, e o backup também não muda (`backupVersion` continua 1).

O template criado pelo RF25 é um registro comum do store `templates`, no formato que `createTemplate` já gera:

```js
{ id, name, createdAt, updatedAt, items: [{ id, name, quantity, unit, priceCents, order }] }
```

Como `getAllTemplates` ordena por `updatedAt` decrescente, o template novo aparece no topo da aba Templates sem nenhum código extra.

## 7. Interfaces
Não há API, integração nem job. Os contratos internos novos ou alterados são:

```js
// src/calc.js
/** RN20: soma delta (±1) mantendo a parte decimal, arredondado a 3 casas. null se o resultado for <= 0. */
export function stepQuantity(value, delta) // stepQuantity(2.5, 1) -> 3.5 · stepQuantity(1, -1) -> null · stepQuantity(1.1, 1) -> 2.1

// src/model.js
/** RN21/RN08: template novo e independente; itens com id novo, sem checked, mesma order. */
export function templateFromList(list, name)

// src/ui/actionSheet.js — ação ganha `disabled` opcional
openActionSheet({ title, actions: [{ label, onSelect, danger?, selected?, disabled? }] })
```

## 8. Requisitos técnicos

| ID | Requisito | Origem | Como verificar |
|---|---|---|---|
| RT01 | No editor, o campo de quantidade fica no layout `[−] [campo] [+]`. Os botões são `type="button"`, têm no mínimo 44 × 44 px e `aria-label` "Diminuir quantidade" / "Aumentar quantidade", e usam as classes de `src/ui/buttons.js` | RF24, RNF06, RNF08 | Inspecionar no DevTools; testar com uma mão no celular |
| RT02 | Os botões aparecem só com a unidade `un`. Trocar o rádio para `kg` esconde os dois (atributo `hidden`), e voltar para `un` mostra de novo. A quantidade digitada não muda na troca | RN20 | Alternar a unidade no editor |
| RT03 | O "+" e o "−" leem o campo com `parseDecimal(..., { maxDecimals: 3 })`, aplicam `stepQuantity` e escrevem o resultado com vírgula decimal (mesma conversão usada ao abrir o editor). Em seguida limpam o erro do campo e atualizam o subtotal, como o evento `input` já faz | RN20, RF12 | 2,5 → "+" → 3,5; subtotal acompanha |
| RT04 | O "−" fica `disabled` quando `stepQuantity(valor, -1)` é `null` ou o campo está vazio/inválido. O estado é recalculado ao abrir, a cada `input` e após cada toque nos botões | RN20 | 1 un → "−" desativado; 0,5 → desativado; digitar 3 → ativo |
| RT05 | Com o campo vazio ou inválido, o "+" escreve `1` | premissa (§17) | Apagar o campo e tocar "+" |
| RT06 | No `focus` dos campos de quantidade e de valor, o conteúdo inteiro fica selecionado, via `setTimeout(() => input.setSelectionRange(0, input.value.length), 0)`. Chamar `select()` direto no `focus` não funciona de forma confiável no iOS, e o `setTimeout` evita que o próprio toque desfaça a seleção. Vale também para o campo que abre com `autofocus` | RN20 | Android: tocar no campo e digitar "3" substitui o "1". iPhone: validar no aparelho depois do deploy |
| RT07 | Em `views/list.js`, o menu "⋮" passa a ter Renomear, **Salvar como template** e Excluir lista, nessa ordem. "Salvar como template" usa `disabled: list.items.length === 0` | RF25, T03 | Abrir o menu numa lista vazia e numa com itens |
| RT08 | A ação abre `promptText({ title: 'Salvar como template', label: 'Nome do template', value: list.name, confirmLabel: 'Criar template' })`. Cancelar não faz nada. Com nome válido, faz `putTemplate(templateFromList(list, name))` e mostra `showToast({ message: \`Template '${name}' criado.\` })`. O usuário continua na lista, que não é alterada nem regravada | RF25, RN21 | Criar e conferir a aba Templates e a lista |
| RT09 | Se o `putTemplate` falhar, aparece `showToast({ message: 'Não foi possível criar o template.' })`, e nada muda na lista. A ação usa a mesma trava `busy` de `rename`/`remove`, para evitar duplo toque | RF25 | Simular a falha lançando um erro no `putTemplate` pelo DevTools |
| RT10 | Nenhum arquivo novo, então o `APP_SHELL` do `sw.js` não muda. Classes Tailwind novas exigem recompilar o `styles/output.css` (com `--minify` antes do commit de deploy) | CLAUDE.md | `git status` mostra o `output.css` alterado; o app abre offline |

## 9. Atendimento dos RNFs
| RNF | Como é atendido nesta revisão | Como verificar |
|---|---|---|
| RNF01 (Android + iPhone) | Os botões são comuns e a seleção ao tocar tem o tratamento do RT06 | Validar nos dois depois do deploy; o iPhone só no aparelho |
| RNF02 (offline) | Não há rede nem arquivo novo | Modo avião depois de atualizar |
| RNF05 (resposta imediata) | Os botões mudam o campo na hora, sem gravar; a gravação continua no "Salvar" | Toques rápidos e seguidos no "+" |
| RNF06 (uma mão, 44 px) | RT01 | Inspeção e uso real |
| RNF08 (acessibilidade) | `aria-label` nos botões, `disabled` real no "−" e no item do menu (ADR-04) | Leitor de tela anuncia "Diminuir quantidade, desativado" |
| RNF10 (inglês no código) | Nomes `stepQuantity`, `templateFromList`, `disabled`; textos da interface em pt-BR | Revisão do diff |

## 10. Segurança
Não muda. O nome do template é texto do usuário e é exibido pelo `html` com escape, como os outros nomes. O `promptText` já valida nome vazio (RN11).

## 11. Estrutura do código e padrões
Seguem o CLAUDE.md: `html` tagged template para a marcação, classes Tailwind sempre completas (nunca montadas dinamicamente), tokens semânticos (`bg-surface`, `text-ink`…) e `tabular-nums` no campo de quantidade, que já tem.

## 12. Estratégia de testes
**Sem testes automatizados** (CLAUDE.md, "No unit tests"). Cada card traz um roteiro de validação manual no navegador, com DevTools e "Update on reload" marcado. As funções puras são conferidas no console:

```js
const { stepQuantity } = await import('./src/calc.js');
stepQuantity(1.1, 1)  // 2.1
```

O comportamento no iPhone é validado pelo usuário no aparelho depois do deploy.

## 13. Repositório e git
Segue a prática atual do repositório:
- **Branch de integração e branch estável:** `main` (uma só). Sem branches de trabalho nem PR.
- **Commits:** `CARD-XXX: título`, um por card, direto na `main`. Versões em commits `Versão X.Y.Z: …`.
- **Publicação:** o push na `main` publica no GitHub Pages. Por isso, só se faz push quando a versão estiver pronta para ir ao celular.

## 14. Ambientes, CI/CD e deploy
Segue o [`docs/deploy.md`](deploy.md): local pelo Live Server e produção no GitHub Pages (`main`, pasta raiz). Não há CI nem variáveis de ambiente.

**Nesta revisão:** os dois cards vão no mesmo deploy, com `APP_VERSION` = **`0.5.0`**. A `0.4.0` já foi publicada e revertida; reaproveitar o número confundiria a tela de Configurações e o nome do cache.

### Comandos do projeto
| Ação | Comando |
|---|---|
| Rodar local | VS Code › Live Server |
| CSS (desenvolvimento) | `./tailwindcss.exe -i styles/input.css -o styles/output.css --watch` |
| CSS (antes do deploy) | `./tailwindcss.exe -i styles/input.css -o styles/output.css --minify` |
| Testes, lint, build, migrations | Não se aplicam |

## 15. Riscos técnicos e spikes sugeridos
| Risco | Impacto | Mitigação | Spike? |
|---|---|---|---|
| A seleção ao tocar não funcionar no iOS (o WebKit às vezes ignora a seleção feita no `focus`) | O usuário volta a ter de apagar o número no iPhone; os botões − / + continuam resolvendo o caso de `un` | RT06 (`setTimeout` + `setSelectionRange`); validar no aparelho depois do deploy e ajustar numa versão seguinte, se preciso | Não: custo baixo, ajuste depois da validação |
| Tocar no "+" com o teclado aberto fecha o teclado (o campo perde o foco) | Pequeno incômodo | Aceito. Os botões servem justamente para não precisar do teclado | Não |
| Template criado sem querer (toque errado no menu) | Template a mais na aba | O nome é confirmado no `promptText`, e o template pode ser excluído na aba Templates | Não |

## 16. Pendências
### Abertas
Nenhuma.

### Resolvidas
| ID | Pendência | Resposta | Data |
|---|---|---|---|
| PEND-01 | Escopo da spec: enxuta ou completa? | Enxuta, apontando para o que já existe (ADR-01) | 2026-12-11 |
| PEND-02 | O aviso depois de "Salvar como template" tem botão "Abrir"? | Não: só a mensagem "Template 'X' criado.", e o usuário continua na lista | 2026-12-11 |

## 17. Premissas assumidas
- Com o campo de quantidade vazio ou inválido, o "+" escreve 1 e o "−" fica desativado (RT05). O refinamento não trata o caso; é o comportamento menos surpreendente.
- A seleção ao tocar vale só para quantidade e valor no editor de item, como diz o RN20. O `promptText` já seleciona o texto, e os demais campos são de texto livre.
- O texto do aviso é "Template '&lt;nome&gt;' criado." e o da falha é "Não foi possível criar o template.". O refinamento deixou os textos para a implementação.
- Os rótulos do prompt são o título "Salvar como template", o campo "Nome do template" e o botão "Criar template".
- `APP_VERSION` sobe para 0.5.0 no deploy desta revisão.

## 18. Rastreabilidade
| RF / RN | Componentes | Tabelas | RT / ADR |
|---|---|---|---|
| RF24, RN20 | `src/ui/itemEditor.js`, `src/calc.js` | — | RT01–RT06, RT10, ADR-02 |
| RF25, RN21 | `src/views/list.js`, `src/model.js`, `src/ui/actionSheet.js`, `src/ui/prompt.js`, `src/ui/toast.js`, `src/db.js` | `templates` (sem mudança de schema) | RT07–RT10, ADR-03, ADR-04 |

## 19. Histórico de versões
| Versão | Data | O que mudou | IDs afetados |
|---|---|---|---|
| 1 | 2026-12-11 | Versão inicial: spec enxuta (ADR-01), cobrindo a revisão de 11/12 do refinamento | RT01–RT10, ADR-01–ADR-04 |
