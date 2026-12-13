# IOS-5 — Proposta de arquivamento do Destinia_IOS (2026-12-13)

> **Proposta, não execução.** Arquivar é decisão do Marcio. Nada foi
> arquivado, fechado ou apagado nesta tarefa.

## Estado medido em 2026-12-13

- Repositório **público**, não arquivado, criado em 2026-11-05, sem
  descrição e sem licença (todos os direitos reservados — ver
  `THIRD_PARTY.md`, IOS-6).
- `main`: 20 arquivos, 62.637 bytes. Só código/documentos próprios;
  nenhum segredo versionado (IOS-4) e nenhum asset de terceiro na
  árvore (IOS-6).
- É a **casca WebView legada** (IOS-1): o iOS nativo vive no
  repositório `sugyua/destinia` (na `main` desde a build 47) e os
  builds no privado `sugyua/Destinia_iOS_Builds`. Este repo está
  parado como produto desde 05/11/2026; os commits recentes são só
  documentação das auditorias IOS-3/4/6.
- 1 item aberto: PR #2 (perf do loopback WebView, desde 2026-11-24),
  já triado como obsoleto para a direção nativa (IOS-3) — fechar é
  decisão do Marcio.
- 7 branches: `main`, `perf/ios-loopback-transfer` (PR #2),
  `fix/ios-loopback-einval-20261105` e 4 branches `muse/*` já
  mergeadas.
- 1 workflow (`ios-ipa.yml`), só manual (`workflow_dispatch`) e
  desenhado para **falhar neste repo público** ("use o repositório
  privado"). Nenhuma release publicada.
- `source.json` (fonte AltStore) não lista nenhum app (`apps: []`):
  ninguém instala nada a partir daqui.

## Opções

### A — Arquivar após o checklist abaixo (recomendada)

- **Prós:** sinaliza de forma inequívoca que o caminho é o nativo;
  impede commits/PRs novos no legado por engano (inclusive de outras
  contas do Muse); preserva todo o histórico e os documentos de
  auditoria legíveis; **reversível** — desarquivar é um clique nas
  configurações, sem perda.
- **Contras:** repo arquivado fica somente leitura: corrigir o README
  ou fechar o PR #2 depois exige desarquivar antes; issues/PRs não
  recebem comentários novos.
- **Por que recomendada:** o repo já cumpre só papel de referência
  histórica, e o arquivamento comunica isso melhor que o aviso no
  README, sem destruir nada.

### B — Manter aberto como está

- **Prós:** zero fricção para eventual consulta/edição; PR #2 pode
  ser revalidado em aparelho se o Marcio quiser.
- **Contras:** continua aparecendo como projeto vivo nas listas e na
  fila das contas; risco de trabalho novo cair no legado (o PR #2
  aberto há ~3 semanas é o exemplo).

### C — Apagar o repositório (não recomendada)

- **Prós:** some da lista de vez.
- **Contras:** **irreversível** na prática (histórico, PR #2 e os
  relatórios IOS-1/3/4/6 somem); o ganho sobre arquivar é só
  cosmético. Não recomendado.

## Checklist pré-arquivo (se a opção A for escolhida)

1. [ ] Decidir o PR #2: fechar como obsoleto (recomendado na IOS-3)
       ou registrar por que fica. Arquivar com PR aberto congela a
       discussão.
2. [ ] Atualizar o ponteiro do README antes de congelar: hoje ele
       cita a branch `ios/b35-fase0` e a build 35; o estado atual é
       iOS nativo na `main` do `destinia`, builds 47–50, builds no
       `Destinia_iOS_Builds`.
3. [ ] Confirmar que nada externo depende daqui: `source.json` sem
       apps (conferido), nenhum `downloadURL` público, workflow só
       manual e bloqueado no repo público (conferido).
4. [ ] Opcional: apagar as 4 branches `muse/*` já mergeadas e
       decidir o destino de `fix/ios-loopback-einval-20261105`
       (apagar branch é decisão separada; não é pré-requisito).
5. [ ] Opcional: clone local de segurança no PC do Marcio
       (62.637 bytes na `main`; histórico pequeno).
6. [ ] Arquivar em Settings → Danger Zone → Archive this repository
       (ação do Marcio ou autorizada por ele; fora do ciclo
       automático).
7. [ ] Registrar no hub `ai-progress-shared` e tirar o repo do mapa
       de foco/painel.

## O que esta proposta não faz

Não arquiva, não fecha o PR #2, não apaga branches e não muda
permissões. Qualquer uma dessas ações espera a decisão do Marcio
entre A (recomendada), B ou C.
