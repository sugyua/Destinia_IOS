# IOS-1 — Inventário completo de `sugyua/Destinia_IOS`

- **Data:** 2026-12-11 (coleta em 2026-12-12 UTC, via API REST do GitHub)
- **Tarefa:** IOS-1 do backlog de melhorias (seção Destinia_IOS)
- **Direção do Marcio:** iOS 100% nativo a 16 fps; depois paridade PC → iOS
- **Método:** somente leitura neste repositório (metadados, árvore recursiva de
  `main`, branches, PRs/issues, commits, conteúdo dos 17 arquivos e cruzamento
  com `sugyua/destinia` e `sugyua/Destinia_iOS_Builds`). Nada foi apagado.

## Resumo executivo

1. **`Destinia_IOS` é o port antigo WebView (legado), não a fonte do iOS
   nativo.** A pasta `DestiniaIOS/` contém apenas a casca SwiftUI + `WKWebView`
   que encapsulava a versão Web/WASM do jogo. Quem procurar aqui o código
   nativo atual vai trabalhar no lugar errado.
2. **A fonte nativa mora em `sugyua/destinia`**: ramo `ios/oficial`
   (`3f1a35e4`, alvo do disparador oficial de build 36) e, para o build 35
   testado, `ios/b35-fase0` (`7ffa4bbe`). Os builds saem do repo privado
   `sugyua/Destinia_iOS_Builds`, que só guarda workflows disparadores.
3. **`Web/` é placeholder vazio por design**: só tem `.keep`; o conteúdo do
   jogo era copiado localmente por `scripts/prepare_web.py` e é ignorado pelo
   git (`Web/*` no `.gitignore`, exceto `.keep`).
4. **O único item aberto é o PR #2** (`perf/ios-loopback-transfer`),
   classificado abaixo como *válido para o legado, obsoleto para a direção
   nativa* — não mergeado nesta tarefa.
5. O banner de legado (IOS-2) **já existe** no README desde 2026-12-07, mas
   aponta para `ios/b35-fase0`/build 35, já superado por `ios/oficial`/build 36.

## 1. Metadados do repositório

| Campo | Valor |
|---|---|
| Repo | `sugyua/Destinia_IOS` (público, não arquivado) |
| Descrição | *(vazia)* |
| Branch padrão | `main` @ `4790a738` |
| Criado / último push | 2026-11-05 / 2026-12-07 (commit do banner de legado) |
| Tamanho | 50 KB (17 arquivos, 42.869 bytes na árvore de `main`) |
| Linguagens | Swift 15.979 B, Python 10.396 B |
| Licença detectada | `NOASSERTION` (há `LICENSE_NOTICE.md`, sem `LICENSE`) |
| Stars / forks / releases | 0 / 0 / 0 |
| Itens abertos | 1 (o PR #2; nenhuma issue aberta nem fechada) |
| Branches | `main`, `fix/ios-loopback-einval-20261105` (mergeada, PR #1), `perf/ios-loopback-transfer` (PR #2) |

## 2. Árvore completa de `main` (24 entradas, sem truncamento)

| Arquivo | Bytes | Papel |
|---|---:|---|
| `README.md` | 1.973 | Banner de legado + explicação do port WebView |
| `LICENSE_NOTICE.md` | 846 | Aviso de terceiros (GAMEVIL/Everple, Unicorn.js GPL-2.0) |
| `CHECKLIST_TESTES.md` | 2.059 | Checklist de validação no iPhone — **todos os itens desmarcados** |
| `project.yml` | 1.602 | Projeto XcodeGen: iOS 16+, Swift 5, bundle `br.sugyua.destinia.private`, versão 0.1.0 (1) |
| `source.json` | 404 | Fonte AltStore Classic **sem nenhum app** (`apps: []`) |
| `.gitignore` | 109 | Ignora `Web/*` (exceto `.keep`), `*.ipa`, `build/`, `upstream/` etc. |
| `DestiniaIOS/Info.plist` | 1.289 | Landscape, tela cheia, ATS só para rede local |
| `DestiniaIOS/Sources/DestiniaIOSApp.swift` | 188 | Entrada SwiftUI (`@main`, tema escuro) |
| `DestiniaIOS/Sources/GameScreen.swift` | 4.898 | Sobe o servidor local e exibe o `WKWebView` |
| `DestiniaIOS/Sources/LoopbackServer.swift` | 10.893 | Servidor HTTP em `127.0.0.1:19406` + API de saves |
| `Web/.keep` | 99 | Placeholder: "preenchida por `scripts/prepare_web.py`" |
| `scripts/prepare_web.py` | 6.725 | Copia/adapta a Web do `destinia` para `Web/` |
| `scripts/check_prepared.py` | 845 | Falha cedo se faltarem arquivos do jogo em `Web/` |
| `tests/test_loopback_config.py` | 1.131 | Testes estáticos do listener loopback |
| `tests/test_prepare.py` | 1.695 | Testes do preparo/patch da Web |
| `.github/workflows/ios-ipa.yml` | 8.018 | Workflow antigo de IPA, só manual e autobloqueante (ver §5) |
| `.github/last-successful-source.txt` | 41 | SHA da origem do último build Web (`3410901f…`) |

## 3. Onde mora cada coisa

### 3.1 `DestiniaIOS/` — casca WebView, não o nativo

- `GameScreen.swift` importa `WebKit`, exige em `Web/` os arquivos
  `index.html`, `worker.js`, `engine.mjs`, `game/assets.bin`,
  `game/libdestinia_jni.so` e `vendor/unicorn_arm.js`, e navega o `WKWebView`
  apenas para `http://127.0.0.1:<porta>` (política de navegação restrita).
- `LoopbackServer.swift` (Network.framework) serve `Web/` e expõe
  `GET/POST/DELETE /api/save`, gravando em `Documents/DestiniaSaves`;
  listener só em loopback (`requiredInterfaceType = .loopback`,
  `acceptLocalOnly = true`), porta fixa 19406 para manter a origem dos saves.
- Ou seja: o jogo rodava como Web/WASM (`.so` ARM32 via Unicorn.js) dentro da
  casca. **Nada aqui é a implementação nativa** perseguida pela meta de 16 fps.

### 3.2 `Web/` — placeholder intencional

Só `.keep`. `scripts/prepare_web.py --repo /caminho/destinia` copiava a versão
Web do `destinia`, aplicava patches de save/CSS para iOS e falhava fechado se
o `engine.mjs` de origem mudasse. Assets proprietários nunca foram commitados
aqui (`.gitignore` + aviso no `.keep`). Sem rodar o preparo, o app compila mas
mostra "Arquivos do jogo ausentes".

### 3.3 Fonte nativa e builds (fora deste repo)

- **Fonte nativa:** `sugyua/destinia`, ramo `ios/oficial` (`3f1a35e4`) — alvo
  do workflow reutilizável de build; o build 35 testado veio de
  `ios/b35-fase0` (`7ffa4bbe`). Fases nativas recentes entraram em
  `ios/oficial` pelos PRs #29 (som) e #30 (save seguro), mergeados em
  2026-12-07; #31/#32 (gráficos/Multi Mode) foram fechados sem merge.
- **Builds:** `sugyua/Destinia_iOS_Builds` (privado, 93 KB) não guarda IPAs no
  git: são 10 workflows disparadores (`native-ios-b29`…`b35`,
  `native-ios-oficial`, `private-ios-ipa`, preservação do build 31 e backup
  Obsidian) + README. O README de lá registra o teste do build 35 no iPhone
  (FPS típico 11,68; meta 16) e chama este repo de "fluxo web legado (não
  usar)". Último push lá: 2026-12-07 (disparador do build 36 via `ios/oficial`).
- **Cadeia antiga no `destinia`:** PRs draft empilhados #24 → #26 → #27 → #28
  (telemetria/perf iOS 0.5.4–0.5.6, builds 29–31, parados desde 2026-11-17,
  bases que não são `main`). São da era pré-`ios/oficial` e não têm relação
  com este repo, além de tratarem do mesmo problema de performance.

## 4. Histórico (11 commits em `main`)

| Data (UTC) | Commit | Resumo |
|---|---|---|
| 2026-12-07 | `4790a738` | docs: avisar que o port WebView é legado e apontar para o nativo |
| 2026-11-05 | `ea875b22` | Merge do PR #1 (correção NWError 22 / loopback) |
| 2026-11-05 | `769554dc`, `98ecf027` | Fix do listener loopback + testes |
| 2026-11-05 | `6f7dd1d6`…`071dbac6` | Criação do projeto 0.1, CI de IPA, fonte AltStore vazia e desativação do build automático público |

Tudo nasceu e parou em 2026-11-05; depois, só o banner de legado (07/12) e o
PR #2 aberto em 24/11 sem merge. O README confirma: "experimental, parado
desde 05/11/2026", sem confirmação em iPhone físico (jogabilidade, FPS,
áudio, gamepad, saves) — coerente com o checklist 100% desmarcado.

## 5. CI, distribuição e segredos (só existência)

- **Workflow** `ios-ipa.yml` ("Antigo build iOS - usar repositorio privado"):
  só `workflow_dispatch` (sem push/schedule) e o primeiro passo **falha de
  propósito** se o repo for público, mandando usar `Destinia_iOS_Builds`.
  Está `active` na API, mas na prática é um guarda-corpo, não um build.
- **Distribuição:** `source.json` não lista app algum; nenhum IPA/release
  neste repo. Correto para um legado público com assets de terceiros.
- **Segredos/assinatura:** nenhum arquivo com nome suspeito na árvore
  (sem `.p12`, `.cer`, `.mobileprovision`, `.key`, `.pem`, `.ipa`) e nenhuma
  referência a `secrets.` nos arquivos lidos. `DEVELOPMENT_TEAM` vazio no
  `project.yml`. (Varredura completa de conteúdo é a IOS-4; aqui só nomes e
  referências óbvias.)

## 6. Classificação do PR #2 — `perf/ios-loopback-transfer` (não mergeado)

- **O quê:** 1 commit (`536b642e`, 2026-11-24), +11/−3 em
  `DestiniaIOS/Sources/LoopbackServer.swift`: envia cabeçalho e corpo em
  ordem no mesmo lote do Network.framework, eliminando a concatenação de cada
  arquivo num novo `Data` (menos cópias de memória no carregamento).
- **Estado:** aberto, não-draft, sem reviews; único check é CodeRabbit
  `skipped` — **nenhuma CI de compilação/teste rodou**. O próprio corpo do PR
  diz que compilação e medição em iPhone estão pendentes. A base é
  `ea875b22`, anterior ao banner de legado, ou seja, está 1 commit atrás de
  `main` (conflito improvável: o commit novo só mexe no README).
- **Classificação (IOS-3):** *tecnicamente válido para o legado, obsoleto para
  a direção atual.* Reduzir cópias no servidor loopback só ajuda o port
  WebView; não contribui para o iOS nativo a 16 fps nem para a paridade
  PC → iOS. Mergear sem teste em aparelho repetiria o padrão "não confirmado
  no iPhone" que o próprio README critica.
- **Recomendação:** decisão do Marcio entre (a) fechar como obsoleto citando
  este inventário, ou (b) se quiser manter o legado compilável, rebase sobre
  `main`, rodar os testes Python e validar no iPhone antes do merge. Nesta
  tarefa ele foi apenas classificado, conforme pedido.

## 7. Achados e riscos

1. **Confusão de nome é o risco principal**: repo público chamado
   `Destinia_IOS` contendo só o legado. O banner do README mitiga, mas a
   descrição do repo está vazia e o banner aponta para `ios/b35-fase0`/
   build 35, já superados por `ios/oficial`/build 36.
2. **Licença `NOASSERTION`**: `LICENSE_NOTICE.md` cobre terceiros, mas não há
   `LICENSE` do código próprio (IOS-6 continua válida).
3. **Nada aqui bloqueia a meta de 16 fps** — e nada aqui a ajuda, exceto como
   referência histórica (ex.: origem fixa de saves, listener loopback).
   Esforço novo deve ir para `destinia` (`ios/oficial`) e
   `Destinia_iOS_Builds`.
4. **Higiene boa para um legado**: sem assets proprietários, sem segredos por
   nome, workflow autobloqueante, fonte AltStore vazia, testes estáticos
   presentes. Não há urgência de segurança conhecida.

## 8. Próximos passos sugeridos (backlog IOS-*)

- **IOS-2 (ajuste):** banner já existe; atualizar o ponteiro para
  `ios/oficial`/build 36 e preencher a descrição do repo como legado.
- **IOS-3 (decisão):** fechar ou revalidar o PR #2 conforme §6 — decisão do
  Marcio, não fechar sem ele.
- **IOS-4:** varredura de segredos/assinatura só-existência (expectativa:
  limpa, pelo §5).
- **IOS-5:** proposta de arquivamento com prós/contras (arquivar é decisão do
  Marcio; o PR #2 aberto precisa de destino antes).
- **IOS-6:** resolver `NOASSERTION` (licença do código próprio ou declaração).
- **IOS-7:** lições do WebView que ainda valem para o nativo (origem fixa de
  saves, loopback, checklist de aparelho).

## Evidências

- API: `GET /repos/sugyua/Destinia_IOS`, árvore recursiva de `main`
  (24 entradas), branches, `pulls?state=all` (2), `issues?state=all` (2, só
  PRs), `commits` (11), conteúdo dos 17 arquivos, PR #2 + arquivos + commits
  + check-runs; cruzamento com branches/PRs de `sugyua/destinia` e
  árvore/README/workflows de `sugyua/Destinia_iOS_Builds`.
- Aceite da IOS-1: árvore, README, item aberto e últimos commits citados com
  evidência — atendido nas seções 2, 3, 4 e 6.
