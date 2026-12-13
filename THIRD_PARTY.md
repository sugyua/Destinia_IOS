# Terceiros e licença — Destinia_IOS

Levantamento de 2026-12-13 (tarefa IOS-6 do backlog de melhorias).
Este documento substitui o antigo `LICENSE_NOTICE.md`: o nome daquele
arquivo fazia o GitHub detectar uma licença não reconhecida
(`NOASSERTION`), embora ele fosse só um aviso. O conteúdo foi preservado
e detalhado aqui.

## O que está versionado neste repositório

A árvore da `main` (19 arquivos) contém **somente código e documentos
próprios do projeto** — nenhum asset, binário ou biblioteca de terceiros:

| Item | Origem |
|---|---|
| `DestiniaIOS/Sources/*.swift`, `DestiniaIOS/Info.plist`, `project.yml` | Código próprio (invólucro SwiftUI + WKWebView + servidor loopback) |
| `scripts/*.py`, `tests/*.py` | Código próprio (preparação/validação do pacote Web) |
| `README.md`, `CHECKLIST_TESTES.md`, `docs/*.md`, `source.json`, `.github/workflows/ios-ipa.yml`, `.gitignore`, `.github/last-successful-source.txt` | Documentos e configuração próprios |
| `Web/.keep` | Marcador vazio; o pacote Web **não** é versionado aqui |

## O que entra só na hora do build (não versionado)

O script `scripts/prepare_web.py` monta a pasta `Web/` a partir de um
checkout local de [sugyua/destinia](https://github.com/sugyua/destinia).
Nada disso fica neste repositório, mas o IPA gerado passa a conter:

- **Engine, marca e recursos originais do Destinia** — pertencem aos
  respectivos titulares, incluindo GAMEVIL/Everple, conforme identificado
  pelo projeto de origem. A biblioteca ARM (`libdestinia_jni.so`) e os
  assets do APK são copiados somente para uso pessoal; o usuário deve ter
  uma cópia lícita. Nenhuma licença sobre esses ativos é concedida aqui.
- **Unicorn.js** (`vendor/unicorn_arm.js`, emulador ARM em WASM) —
  licenciado sob GPL-2.0, conforme o `UNICORN-LICENSE.txt` que acompanhava
  o pacote Web do repositório de origem. Quem distribuir um IPA com esse
  componente precisa cumprir os termos da GPL-2.0.
- **Fontes Web do próprio Destinia** (`engine.mjs`, `app.mjs`,
  `worker.js`, `index.html`, `style.css`) — código do projeto
  sugyua/destinia, copiado e adaptado localmente pelo script.

Não publique o IPA nem os assets empacotados sem revisar direitos e
obrigações legais. Uso pessoal apenas, sem distribuição pública.

## Licença do código próprio

Este repositório **não tem arquivo de licença**: vale o padrão de todos
os direitos reservados sobre o código próprio. Adicionar uma licença
permissiva (ex.: MIT só para o invólucro Swift/scripts) é decisão do
Marcio e não foi aplicada nesta tarefa — o mesmo critério adotado para o
jujutsu-rpg (manter sem licença por ora, decisão reversível).
