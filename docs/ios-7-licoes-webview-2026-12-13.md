# IOS-7 — Lições do port WebView que ainda valem para o nativo

Data: 2026-12-13. Fontes: código e documentos deste repositório na `main`
(`README.md`, `CHECKLIST_TESTES.md`, `project.yml`,
`DestiniaIOS/Sources/GameScreen.swift`, `scripts/prepare_web.py`,
`docs/inventario-ios-1-2026-12-11.md`).

Este port (SwiftUI + `WKWebView` + Unicorn.js/WASM sobre a `.so` ARM32) é o
caminho legado; o iOS atual é o nativo no repositório `destinia`. A pergunta
da IOS-7 é o que daqui ainda vale lá. Resumo: **a arquitetura não vale; os
cuidados de borda valem** — identidade dos saves, falha fechada, validação
em aparelho e separação de terceiros.

## O que ainda vale

1. **Identidade estável dos saves.** O servidor interno usava porta fixa
   (`127.0.0.1:19406`) só para a origem — e portanto o `localStorage` — não
   mudar entre aberturas. O equivalente nativo é o bundle ID
   (`br.sugyua.destinia.private`): trocar identificador ou conta pode
   perder os saves antigos, e desinstalar sem backup apaga tudo. Regra que
   fica: nunca mudar bundle ID sem plano de migração de saves, e avisar
   antes de qualquer reinstalação com outra conta.
2. **Exclusão de save precisa atravessar todas as camadas.** O patch em
   `scripts/prepare_web.py` mostra o bug clássico: apagar no motor
   (`codex.erase`) não bastava — era preciso limpar também o mapa em
   memória (três variantes do caminho) e persistir a exclusão no disco,
   senão o personagem ressuscitava ao reiniciar. No nativo, o teste que
   importa é o mesmo: excluir, fechar o app por completo, reabrir e
   confirmar que não voltou (já está no `CHECKLIST_TESTES.md`).
3. **Falhar fechado ao adaptar.** `prepare_web.py` exige contagem exata
   (`count(...) != 1` → erro) antes de aplicar cada patch e monta o pacote
   numa pasta `Web.staging`, só renomeando no fim — uma preparação que
   quebra no meio nunca deixa um pacote meio-pronto. O padrão vale para
   qualquer script que transforma fontes/assets do nativo: validar antes,
   montar em staging, publicar por renomeação.
4. **Conferir o pacote antes de abrir, com saída para o usuário.**
   `GameScreen.swift` verifica a lista de arquivos obrigatórios antes de
   subir o servidor e, em vez de tela preta, mostra o erro em português com
   botão "Tentar novamente". No nativo: checagem de assets na abertura e
   mensagem acionável valem mais que crash silencioso.
5. **Superfície de rede mínima.** Listener só em loopback
   (`requiredInterfaceType = .loopback`, `acceptLocalOnly = true`) e
   política de navegação que só permite a própria origem — o app não
   navegava para fora. Se o nativo tiver qualquer servidor local
   (telemetria, transferência), o padrão é o mesmo: loopback apenas,
   lista de permissão explícita, nada de escutar na rede local por padrão.
6. **Offline e tela cheia são requisitos, não enfeite.** Landscape
   travado, status bar oculta, safe areas respeitadas nos controles,
   `touch-action` sem zoom interferindo nas coordenadas. O checklist de
   aparelho cobre isso e continua aplicável ao nativo quase item a item
   (safe areas/Dynamic Island, retorno da tela bloqueada, uso sem Wi-Fi).
7. **Sem teste em aparelho, não há fato.** Este port parou em 05/11/2026
   com o `CHECKLIST_TESTES.md` 100% desmarcado: jogabilidade, FPS, áudio,
   gamepad e restauro de saves nunca foram confirmados no iPhone. A lição
   é a que o nativo já incorporou (medição de FPS por build): candidato
   "pronto" sem rodada no aparelho é hipótese, e o checklist deve dizer
   isso explicitamente, como este diz.
8. **Terceiros fora do git, só no build.** Engine/assets da
   GAMEVIL/Everple e o Unicorn.js (GPL-2.0) nunca foram versionados aqui;
   entravam só no pacote montado, com o aviso em `THIRD_PARTY.md`. O
   nativo deve manter a mesma separação: código próprio no repositório,
   material de terceiros identificado e fora da distribuição pública.
9. **IPA não assinado + assinatura local funciona como fluxo pessoal.**
   Workflow no macOS compilava sem assinatura e a instalação era via
   Sideloadly, com renovação preservando saves enquanto o bundle ID fosse
   o mesmo. É o mesmo modelo dos builds nativos atuais; a parte frágil
   continua sendo a renovação periódica da conta gratuita.

## O que não aproveita

- **Unicorn.js/WASM e a `.so` ARM32**: emulação dentro de WebView é o
  oposto da meta de iOS 100% nativo a 16 fps; nenhum ganho de performance
  daqui (inclusive o PR #2, de transferência no loopback) transfere.
- **`WKWebView`, servidor HTTP embutido e `localStorage`**: eram a casca,
  não o jogo. O nativo não precisa de nenhum dos três.
- **Patches de CSS/texto no pacote Web** (`ios-overrides.css`, trocas de
  strings do Google Drive): específicos da versão Web, que foi removida
  do `destinia`.
- **`source.json` da AltStore sem apps**: nunca houve IPA público estável
  daqui; não é um canal de distribuição a retomar.

## Conclusão

Nada de código daqui deve ser portado. O que fica é o conjunto de cuidados
acima — principalmente identidade estável dos saves (item 1), exclusão que
atravessa camadas (item 2) e a disciplina de só afirmar o que foi medido
no aparelho (item 7). Com este documento, a série IOS-1..7 está completa;
o destino do repositório (arquivar ou manter) segue a proposta da IOS-5,
decisão do Marcio.
