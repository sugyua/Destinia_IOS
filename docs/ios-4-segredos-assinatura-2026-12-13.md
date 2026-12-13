# IOS-4 — Auditoria de segredos/assinatura (2026-12-13)

Escopo: procurar certificados, provisioning profiles, chaves e tokens
versionados no `Destinia_IOS`. Este relatório cita só caminhos e tipos de
padrão — nenhum valor de segredo.

## Método

1. Árvore completa da `main` (commit `1b55a40`, recursiva, sem truncamento):
   19 arquivos.
2. Extensões de risco na árvore atual e nas árvores dos 13 commits da
   história: `.p12`, `.cer`, `.mobileprovision`, `.provisionprofile`,
   `.keychain`, `.pem`, `.key`, `.ipa`, `.xcarchive`, `.env`.
3. Varredura de conteúdo dos 19 arquivos da `main` por padrões: bloco de
   chave privada, token do GitHub, chave AWS, `Bearer` literal, atribuição
   de senha, atribuição de `api_key`/`secret`/`token` com literal, contexto
   `secrets.*` do Actions e referências a `.env`.

## Achados

- **Nenhum segredo versionado.** Zero arquivos com extensão de
  certificado/chave/perfil na `main` e em toda a história (13 commits).
  Zero ocorrências dos padrões de conteúdo acima.
- **Assinatura desligada por desenho:** `.github/workflows/ios-ipa.yml`
  (linhas 146–147) compila com `CODE_SIGNING_ALLOWED=NO` e
  `CODE_SIGNING_REQUIRED=NO`, gerando IPA sem assinatura; o workflow não
  usa nenhum `secrets.*`. `project.yml` (linhas 13–14) tem
  `CODE_SIGN_STYLE: Automatic` e `DEVELOPMENT_TEAM` vazio — nenhum Team ID
  versionado.
- As únicas menções a extensões de certificado estão em
  `docs/inventario-ios-1-2026-12-11.md` (linha 130), que já registrava a
  ausência; esta auditoria confirma com varredura completa.
- O repositório é público e o workflow (só `workflow_dispatch`) se recusa a
  rodar fora de repositório privado — comportamento já conhecido do legado
  (ver IOS-1/IOS-3), sem relação com segredo exposto.

## Lacuna preventiva corrigida neste PR

O `.gitignore` cobria `*.ipa`/`*.xcarchive`, mas não certificados, perfis
nem `.env`. Adicionados padrões preventivos (`*.p12`, `*.cer`,
`*.mobileprovision`, `*.provisionprofile`, `*.keychain`, `*.pem`, `*.key`,
`.env`, `.env.*` com exceção de `.env.example`) para que um arquivo de
assinatura solto na pasta nunca entre num commit por engano. Nenhum arquivo
versionado casa com os padrões novos.

## Limites

- Varredura por padrões conhecidos; não substitui scanner dedicado
  (gitleaks/trufflehog) nem cobre segredo ofuscado/dividido.
- Só a `main` e sua história foram varridas; branches abertas (ex.: a do
  PR #2) não entraram no conteúdo, apenas a `main` atual.
