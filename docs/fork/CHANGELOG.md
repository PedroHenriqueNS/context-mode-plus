# Changelog (context-mode-plus)

## 2.2.23-plus.1 — 2026-12-22

- Base atualizada para o upstream context-mode 2.2.23 (27 versões e 724 commits desde a 2.1.7). Principais novidades: OMP (oh-my-pi) como 11º agente; reindexar um caminho ou URL substitui o texto antigo; a retenção roda mesmo com outra sessão aberta; falhas de ferramentas entram no journal; saídas grandes são gravadas em partes depois da resposta; muitas correções de setup, doctor, busca e Windows.
- **Atenção:** o banco do projeto (`context.db`) migra do esquema 6 para o 12, sem volta. Reinicie todas as sessões abertas depois de atualizar; os hooks e servidores ainda na 2.1.7 passam a receber `SCHEMA_STALE`.
- Mantido do fork: identidade própria, `ctx_search` com `sort: "timeline"` devolvendo a página mais recente (agora também dentro de uma única fonte) e o gate com `HOME` temporário.
- Identidade do fork aplicada ao código novo: o rollback e o `--remove` do setup desfazem o marketplace `context-mode-plus` (e nunca o do upstream), `install.md`, a página do OMP, o User-Agent do `ctx_index` com `url` e a mensagem que interrompe o upgrade da 1.x.
- Os jobs novos `fixed-on-main` e `ci-verified` não rodam no fork.
- A variável de ambiente que mudava o gatilho de substituição deixou de ter efeito (decisão do upstream): os 4.096 bytes são constantes.

## 2.1.7-plus.1 — 2026-11-10

- Nova base: upstream context-mode 2.1.7, reescrita completa (Node 24.15+, `node:sqlite`, ferramentas `ctx_execute`, `ctx_batch`, `ctx_index`, `ctx_search`, `ctx_resume`, …). As mudanças do fork 1.x foram descartadas: a 2.x já cobre o eco de código e a deduplicação em lote, e torna desnecessários os lembretes, o filtro de subagentes, o reparo do registro e o adiamento do Bash ao RTK.
- Identidade do fork no Claude Code: `context-mode@context-mode-plus` do marketplace `context-mode-plus`; `ctx_upgrade` e o doctor mostram o comando de atualização do fork; o doctor (D1) lê as tags de release deste repositório; relatórios de problema vão para `PedroHenriqueNS/context-mode-plus`.
- `ctx_search` com `sort: "timeline"` e sem cursor devolve a página mais recente (a 2.x devolvia a mais antiga).
- O gate roda todas as camadas com `HOME` temporário e sem `CLAUDE_CONFIG_DIR`/`CONTEXT_MODE_DATA_DIR`; os testes unitários rodam por glob (Node 24.22).
- Os workflows de release (npm), estatísticas, semanal e triagem de issues do upstream não rodam no fork.
- Removida a seção RTK do doctor. As regras de `~/.claude/context-mode-usage.md` passam a vir de um `@import` no `~/.claude/CLAUDE.md`.

## 1.0.169-plus.3 — 2026-10-16

- `ctx_search` com `sort: "timeline"` devolve as entradas mais recentes (em ordem cronológica); antes devolvia as mais antigas.

## 1.0.169-plus.2 — 2026-10-16

- O `doctor` lê a listagem real do `rtk pipeline show` do RTK 1.0.1 (antes esperava TOML).
- A ferramenta MCP `ctx_doctor` também mostra a seção RTK (antes só o doctor da CLI).

## 1.0.169-plus.1 — 2026-10-16

- Identidade do fork (`context-mode-plus`, marketplace próprio), migração do upgrade e autocorreção do registro de plugins.
- Sem eco de código: `ctx_execute` e `ctx_execute_file` não devolvem mais o código executado ao modelo (o índice mantém a proveniência).
- Regras do usuário como fonte única: `~/.claude/context-mode-usage.md` substitui o bloco embutido quando existe.
- Injeção ciente de ferramentas nos subagentes: só recebem o bloco os que realmente podem chamar as ferramentas ctx.
- Bash ciente do RTK e `doctor`: com o hook do RTK ativo, redireciona com `deny` em vez de `modify`, e o `doctor` verifica o RTK.
- Lembretes orientados a eventos: Read/Bash grandes disparam o aviso após o resultado, no lugar do aviso único por sessão.
- Deduplicação em lote: seção que casa várias consultas do `ctx_batch_execute` aparece uma vez; as demais recebem uma linha de referência.
