# Destinia iOS — port pessoal experimental (WebView, legado)

> **Aviso: este port WebView é experimental e hoje é o caminho legado.**
> O trabalho atual do Destinia no iOS é o **nativo**: código no ramo
> `ios/b35-fase0` de [sugyua/destinia](https://github.com/sugyua/destinia)
> e builds no repositório privado `sugyua/Destinia_iOS_Builds`
> (versão 0.5.7, build 35). Use o caminho nativo para instalar e testar.
> Este repositório fica guardado como referência do port antigo.

## O que é (este projeto)

Projeto independente que encapsula a versão Web/WASM do
[Destinia para PC/Web](https://github.com/sugyua/destinia) num app iOS
horizontal e offline, com SwiftUI + `WKWebView`. Reusa a `.so` ARM32 do
Android via Unicorn.js/WASM (não roda o binário Android direto em arm64)
e copia os assets do APK já extraído no repositório de origem.

## Como funcionava

- Servidor HTTP embutido só em `127.0.0.1:19406` (não precisa de internet
  para jogar).
- Saves em `Documents/DestiniaSaves`, com `GET/POST/DELETE /api/save`.
- Workflow no macOS que compilava um IPA não assinado, para assinar
  depois no Windows (Sideloadly).

## Estado atual / versão

- **Experimental, parado desde 05/11/2026** (último commit: merge do
  PR #1, correção de loopback). Versão 0.1 experimental.
- **Não confirmado no iPhone físico:** jogabilidade, FPS, áudio (não há
  áudio nativo aqui), gamepad e restauro de saves.
- A fonte AltStore Classic (`source.json`) deste repo **não lista nenhum
  app**: não há `downloadURL` público e estável para um IPA daqui.
  Não instale por ela.

## Limites conhecidos

- O jogo precisa ser salvo pelos comandos do próprio Destinia; fechar o
  app sem salvar pode perder o progresso recente.
- Um app instalado com outro identificador/conta pode perder os saves
  antigos. Não desinstale sem backup.
- O IPA inclui código e recursos originais da GAMEVIL/Everple: uso
  pessoal apenas, sem distribuição pública.

## Terceiros e licença

O que é código próprio, o que só entra no build (engine/assets da
GAMEVIL/Everple, Unicorn.js GPL-2.0) e a situação da licença estão em
[THIRD_PARTY.md](THIRD_PARTY.md). Sem arquivo de licença: todos os
direitos reservados sobre o código próprio.
