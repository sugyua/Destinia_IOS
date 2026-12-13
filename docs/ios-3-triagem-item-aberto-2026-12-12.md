# IOS-3 — Triagem do item aberto de `sugyua/Destinia_IOS`

- **Data:** 2026-12-12
- **Item:** PR #2 — "iOS: reduz cópias de memória no carregamento do jogo"
  (`perf/ios-loopback-transfer`, aberto em 2026-11-24)
- **Classificação:** **obsoleta para a direção atual; tecnicamente válida
  apenas para o legado WebView.** Não é "resolvida no destinia" no sentido
  de código equivalente portado: o problema que ela ataca (cópia extra ao
  servir arquivos pelo servidor loopback do WebView) não existe no iOS
  nativo. **Nada foi fechado nesta triagem** — o destino do PR é decisão do
  Marcio.

## Evidências (conferidas em 2026-12-12 via API)

1. **É o único item aberto** do repositório (1 issue/PR aberto; nenhuma
   issue aberta). Sem atualização desde 2026-11-24T14:22:16Z.
2. **Diff pequeno e isolado:** 1 arquivo
   (`DestiniaIOS/Sources/LoopbackServer.swift`), +11/−3, commit `536b642e`.
   Em vez de concatenar cabeçalho+corpo num novo `Data` por arquivo, envia
   os dois em ordem no mesmo `connection.batch` do Network.framework, com
   guarda para corpo vazio e cancelamento em erro do cabeçalho.
3. **Sem validação:** nenhum review; único check é CodeRabbit `skipped`
   (revisão manual exigida); único comentário é aviso de billing do Qodo.
   O próprio corpo do PR declara pendentes a compilação e a medição de
   memória/tempo de abertura em iPhone. Nenhuma CI de compilação/teste rodou.
4. **Base atrasada, sem conflito esperado:** a base `ea875b22` (merge do
   PR #1, 2026-11-05) está atrás da `main` atual, que só avançou em
   documentação (banner de legado e inventário IOS-1) — o arquivo tocado
   pelo PR não mudou na `main`.
5. **O contexto mudou desde a abertura:** o README declara este repo o
   caminho legado WebView, parado desde 2026-11-05 e nunca confirmado em
   iPhone físico. A fonte iOS nativa vive em `sugyua/destinia`
   (`ios/TCIProbe/` na `main`, build 47 oficializado e builds seguintes
   publicados), onde **não há `LoopbackServer`** nem servidor HTTP local
   servindo o jogo — logo não há onde "portar" esta otimização, nem ela
   contribui para a meta de 16 fps ou para a paridade PC → iOS.
6. Esta classificação confirma e atualiza a §6 do inventário IOS-1
   (`docs/inventario-ios-1-2026-12-11.md`), feita quando a fonte nativa
   ainda era descrita por branches; hoje ela está na `main` do destinia.

## Opções para o Marcio

- **A (recomendada): fechar o PR #2 como obsoleto**, citando esta triagem.
  Motivo: otimiza só o legado parado, nunca foi compilado nem medido em
  aparelho, e manter aberto um PR de performance num repo legado convida
  agentes futuros a trabalhar no lugar errado. Fechar não apaga o commit:
  a branch pode ser reaberta se o legado voltar a importar.
- **B: manter o legado compilável** — atualizar a branch sobre a `main`,
  rodar os testes Python do repo, compilar e medir em iPhone antes de
  qualquer merge. Só faz sentido se houver plano real de voltar ao WebView.
- **C: deixar aberto sem prazo** — não recomendado: é o estado atual há
  ~18 dias e só acumula ambiguidade (inclusive bloqueia a proposta de
  arquivamento IOS-5, que precisa de destino para este PR antes).

## Aceite da IOS-3

Classificação registrada com evidência (acima); PR não fechado, não
mergeado e sem alteração de código nesta tarefa.
